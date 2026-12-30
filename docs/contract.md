# Контракт add-on'а Synth

> 🌐 [English](./en/contract.md) · **Русский**

> **Аудитория:** авторы внешних сервисов-надстроек (add-on'ов) Synth.
> **Основание:** [AD-086](https://gitverse.ru/itphx/synth) (зонтик расширяемости,
> класс «внешние сервисы-надстройки») и [AD-090](https://gitverse.ru/itphx/synth)
> (Extension API v1: жёсткое разделение Plugin ≠ Add-on ≠ Declarative).
> **Эталон-образец:** внешний сервис-демонстратор (add-on со своей доменной логикой).

Этот документ — часть **общего шаблона add-on'а** и его **канонический источник**
по контракту интеграции: что именно должен делать внешний сервис, чтобы его можно
было подключать к Synth предсказуемо и безопасно. Справочник конфигурации —
[configuration.md](./configuration.md), деплой — [deployment.md](./deployment.md).

---

## 1. Что такое add-on (и чем он НЕ является)

**Add-on** — это **внешний сервис-надстройка**: отдельный процесс/контейнер со
**своим** репозиторием, релизным циклом, образами и деплоем. Он общается с Synth
исключительно по **публичным контрактам**: API v2, MCP и внешние события
([AD-089](https://gitverse.ru/itphx/synth)).

Три класса расширений Synth разведены жёстко (AD-090) — их нельзя смешивать:

| Класс | Что запускается | Носитель | Доступ к internals |
|---|---|---|---|
| **Plugin** | код **в процессе core** | JS-бандл, `import()` через Extension API | да (под permission-слоем) |
| **Add-on** | **внешний сервис** в своём процессе | образ + `docker-compose`/Helm | **нет** |
| **Declarative** | ничего (данные) | файлы контента (скиллы, агенты, MCP-сервера, маршруты) | нет |

Что из этого следует для add-on'а:

- ✅ **основной безопасный путь расширения** — вынесенный сервис работает по уже
  отлаженным границам (API v2 / MCP / события) и не требует компромисса
  «сторонний код внутри ядра» (AD-090);
- ❌ add-on **не монтируется в процесс core** и **не является плагином** —
  термины не синонимы, «плагин-сервис» запрещён;
- ❌ add-on **не имеет хуков и точек расширения Extension API** (hooks,
  `ToolRegistry`, `ProviderFactory`, UI-слоты) — это доступно только плагинам;
- ❌ add-on **не получает прямого доступа к internals** ядра: ни к `FileStore`,
  ни к `GatewayProvider`, ни к сессиям в обход API;
- ⚠️ **LLM внутри сервиса не держим:** текст/решения генерирует агент Synth, а
  add-on делает детерминированную работу (реестр, хранение, рендер, публикация,
  транспорт). Нужен LLM — вызывайте его **через Synth**, а не поднимайте свой.

Add-on разрешён в **любом режиме** (standalone, hybrid, managed) и общается с
Synth по тем же адресам, что и любой внешний клиент.

---

## 2. Точки интеграции

| Канал | Транспорт | Что даёт | Ключевые точки | Аутентификация |
|---|---|---|---|---|
| **API v2** | HTTP (Hono), базовый путь `/api/v2` | Чтение/запись сессий, проектов, сообщений; приём событий | `GET /health`; `GET /sessions`, `GET/POST /sessions`; `POST /sessions/:id/messages`; `POST /events`; `GET/POST/DELETE /events/bindings` | `Authorization: Bearer <ключ>` (роли `ADMIN`/`USER`/`LEAD`/`AUDITOR`); health — без auth |
| **MCP** | stdio (для локального движка) или Streamable HTTP | Отдать агенту свои инструменты | Тулы MCP; имена неймспейсятся `{server}_{tool}` | По правилам MCP-сервера (токен в заголовке/аргументах) |
| **Внешние события (ingest)** | HTTP `POST /api/v2/events` | Приносить события в Synth (сообщения мессенджера, вебхуки) | Тело: `source`, `type`, `payload`, `identity`, `dedupKey` | `requireAuth` **или** API-ключ привязки `Authorization: Bearer synth_evt_…` |
| **Привязки событий** | HTTP `/api/v2/events/bindings*` | Связать источник с сессией/проектом, выпустить ключи | `GET/POST/DELETE /events/bindings`; `POST /bindings/:id/keys`; `PATCH .../keys/:keyId`; `POST .../keys/:keyId/revoke` | `requireAuth` (чтение), `ADMIN`/`LEAD` (мутации) |
| **Чтение событий (push)** | SSE `GET /api/v2/events`; WS `/ws/events` | Получать поток событий Synth в реальном времени | — | Требуют аутентификации (Bearer/сессия) |
| **UI-панели аддона** | HTTP `/api/v2/addons/<name>/ui/*` (прокси Synth) + `postMessage`-мост | Встроить свой UI в рабочую область Synth (вкладки `addon-panel`) | `provides.ui` манифеста (§4.2); `uiBaseUrl` — в Synth (ADMIN); мост `synth:hello` / `synth:context` (`token`) / `synth:theme` | `requireAuth` Synth на документе/статике; панельный токен (`Authorization: Bearer`) на `fetch()` из sandboxed-iframe; прокси добавляет `X-Synth-*` |

Пояснения:

- **База API v2.** Все маршруты, кроме `GET /health`, требуют аутентификации;
  без ключа — `401`. Базовый URL в dev — `http://localhost:5000/api/v2`.
  Подробности — документация API v2 в репозитории Synth (AD-017).
- **MCP.** Add-on может отдать агенту инструменты **двумя** способами: локальный
  **stdio**-сервер (движок сам спавнит процесс — `node dist/index.js --mcp`)
  либо **Streamable HTTP**-эндпоинт (пример — `node dist/index.js --http`;
  MCP отдаётся на том же HTTP-сервере, путь `/mcp`). Synth регистрирует
  MCP-серверы в реестре (AD-071) и неймспейсит инструменты как
  `{serverName}_{toolName}` — поэтому тул `example_ping` сервера
  `synth-addon-example` виден агенту как `synth-addon-example_example_ping`.
  Для внешнего аддона адрес/порт/путь MCP объявляются в `provides.mcp` (§4.1) и
  регистрируются авто-установкой (см. [deployment.md](./deployment.md)). Аддон,
  обслуживающий несколько сред, добавляет в путь тенант (`/mcp/{tenant}`).
- **Внешние события (AD-089).** Каждый вызов `POST /api/v2/events` несёт как
  минимум поля:
  - `source` — идентификатор источника (например, `telegram`);
  - `type` — тип события (например, `message`, `callback_query`);
  - `payload` — произвольное тело;
  - `identity` — сведения о пользователе источника (маппинг в профиль/RBAC);
  - `dedupKey` — ключ дедупликации (повторный вызов с тем же `dedupKey`
    отбрасывается — **add-on обязан присылать стабильный `dedupKey`**).

  Аутентификация приёма: либо обычный пользовательский ключ (`requireAuth`), либо
  **API-ключ привязки** (`Authorization: Bearer synth_evt_…`) — тогда `source`/чат
  берутся из привязки, а пользовательские креды не нужны. Использование ключа
  пишется в журнал Router (`GET /api/v2/events/journal`). При
  `events.enabled: false` приём отвечает `503`. Per-key лимит (`KeyRateLimiter`)
  даёт `429 RATE_LIMITED`.
- **Привязки и ключи.** `EventBinding` связывает источник с целевой сессией;
  ключ привязки выпускается через `POST /events/bindings/:id/keys` (секрет
  `synth_evt_<base64url>` отдаётся **один раз**, at-rest хранится только
  sha256-хеш). Обновление/отзыв — `PATCH .../keys/:keyId` и
  `POST .../keys/:keyId/revoke`.
- **Чтение событий.** SSE `GET /api/v2/events` и WS `/ws/events` требуют
  аутентификации; используйте их, если add-on'у нужно **реагировать** на события
  Synth, а не только приносить свои.
- **UI-панели аддона.** Если у аддона есть собственный UI, он объявляется в
  `provides.ui` (§4.2) и раздаётся **через прокси Synth** — свой origin и логин
  не нужны; встраивание в рабочую область идёт `iframe`'ом с
  `postMessage`-мостом (§4.2).

> **Чего у add-on'а нет.** Хуки жизненного цикла (`pre_tool_use`, `session_start`,
> …), `ToolRegistry`, `ProviderFactory`, UI-слоты и вообще любой доступ к процессу
> ядра — это Extension API **плагинов** (AD-090). Add-on живёт вне процесса и
> пользуется только перечисленными выше публичными контрактами.

---

## 3. Обязательные требования к add-on'у

Сервис считается корректным add-on'ом, если выполняет всё перечисленное.

1. **`GET /health` без аутентификации.** Возвращает `200` и JSON вида
   `{ "status": "ok", "version": "…" }`. Используется деплоем (liveness/readiness),
   Helm-пробами и внешним мониторингом. Остальные маршруты могут требовать
   Bearer-токен.
2. **Конфигурация через env (приоритет CLI-флаг > env > файл секретов >
   дефолт).** Плюс правило: **пустая/whitespace-only строка = отсутствие
   значения**. Это критично для движка, где подстановка `{env:VAR}` при незаданной
   переменной даёт пустую строку, а не `undefined`. Реализация — единый хелпер
   `envOr` (`apps/example/src/config.ts`). Полный справочник —
   [configuration.md](./configuration.md).
3. **Секреты — вне git и не в логах.** Токены/ключи/пароли не хранятся в
   репозитории; в K8s — Secret (`existingSecret`, пример — `examples/secret.yaml`),
   локально — env или каталог секрет-файлов вне git. В образ и в логи секреты не
   попадают: вывод в лог — только факт «секрет задан/не задан».
4. **Идемпотентность и дедупликация входов.** Повторная доставка одного и того
   же события не должна порождать дубликатов: add-on сам дедуплицирует входные
   события (по стабильному `dedupKey`/`update_id`/id сообщения) **до** отправки в
   Synth, а в `POST /api/v2/events` передаёт стабильный `dedupKey`.
5. **Dry-run без секретов.** Без токенов внешней системы сервис не падает, а
   работает в режиме dry-run (методы не делают сетевых вызовов, возвращают
   предсказуемый результат).
6. **Структурированные логи.** Логи — с префиксом сервиса (`[addon] …`),
   сообщения на русском; в логи не попадают секреты и полные тела приватных
   сообщений. Ошибки HTTP — единый формат `{ error: { code, message } }`.
7. **Явный круг обязанностей.** Каждый сервис отвечает за свой узкий домен;
   **LLM внутрь сервиса не тянем** — генерацию/понимание делает движок Synth.
8. **Хранение — по модели Synth.** Если сервису нужно состояние — JSON через
   FileStore (атомарная запись `*.tmp.<uuid>` → `rename()`, AD-005), а не
   разрозненные самодельные форматы.
9. **Egress через прокси (при необходимости, AD-088).** Исходящие запросы к
   внешнему миру — через единый egress-слой/прокси, если он задан
   (`createProxyAgent` в `packages/example-lib/src/egress.ts`).

---

## 4. Совместимость и версионирование

Совместимость с Synth описывается манифестом **`synth.pack`** в корне репозитория:

```json
{
  "name": "@itphx/synth-addon-example",
  "version": "0.0.0",
  "kind": "addon",
  "host": "^0.9.0",
  "contracts": { "apiV2": "^2", "events": "^1", "mcp": "^1" },
  "description": "Пример внешнего сервиса-надстройки Synth",
  "provides": {
    "mcp": {
      "name": "synth-addon-example",
      "transport": "http",
      "port": 7100,
      "path": "/mcp",
      "description": "Пример MCP-сервера шаблона add-on'а (тул example_ping)"
    },
    "skills": [{ "name": "example", "path": "skills/example" }]
  }
}
```

| Поле | Смысл |
|---|---|
| `name` | Полное имя пакета/сервиса (совпадает с `package.json` приложения) |
| `version` | Версия add-on'а (semver) |
| `kind` | Всегда `addon` (жёсткая терминология AD-090) |
| `host` | Диапазон **совместимых версий Synth** (semver-range по версии ядра) |
| `contracts` | Диапазоны версий используемых контрактов: `apiV2`, `events`, `mcp` |
| `description` | Краткое описание |
| `provides` | **Необязательно.** Что аддон ставит в Synth: MCP-сервер, скиллы и/или UI-панели (см. §4.1–4.3) |

Правила:

- **Semver.** Ломающие изменения публичного контракта add-on'а (маршруты, формат
  событий, имена MCP-тулов) — это major; обратно совместимые добавления — minor.
- **`host` и `contracts`** проверяются при установке/подключении: если версия
  Synth или контракта вне диапазона — add-on считается несовместимым.
- **Окно deprecation.** Устаревший контракт объявляется заранее и поддерживается
  как минимум один минорный релиз ядра, по аналогии с политикой AD-086.
- Реестр/каталог add-on'ов и trust/install-policy — по образцу AD-068
  (переиспользуется единая инфраструктура доверия).

### 4.1 `provides` — что аддон ставит в Synth

`provides` описывает **декларативные ресурсы** аддона, которые устанавливаются в
инстанс Synth при деплое (авто-установка Helm-чарта, `autoInstall.enabled=true`;
см. [deployment.md](./deployment.md) «Авто-установка ресурсов»). Поля
необязательны и независимы:

```json
"provides": {
  "mcp": { "name": "<registry-name>", "transport": "http", "port": 7101, "path": "/mcp/{tenant}", "description": "…" },
  "skills": [{ "name": "<skill-name>", "path": "skills/<skill-name>" }],
  "ui": {
    "basePath": "/",
    "singleTab": true,
    "panels": [{ "id": "<panel-id>", "title": "…", "path": "/", "scope": "global" }]
  }
}
```

| Поле | Смысл |
|---|---|
| `provides.mcp.name` | Имя MCP-сервера в реестре Synth (AD-071); тулы видны агенту как `{name}_{tool}` |
| `provides.mcp.transport` | `http` (Streamable HTTP) или `sse`; `stdio` для внешнего аддона не используется |
| `provides.mcp.port` | Порт MCP-сервера (совпадает с `service.mcpPort`/`service.port` чарта) |
| `provides.mcp.path` | Путь MCP; `{tenant}` подставляется значением `autoInstall.tenant` |
| `provides.mcp.description` | Человекочитаемое описание сервера (попадает в блок `mcp.servers` промпта) |
| `provides.skills[].name` | Имя скилла (AD-046): строчные латинские буквы/цифры, разделитель — дефис |
| `provides.skills[].path` | Каталог скилла с `SKILL.md` (относительно корня репозитория) |
| `provides.ui` | UI-панели аддона в рабочей области Synth: `basePath`, `panels[]`, `singleTab?` (подробно — §4.2) |

### 4.2 UI-панели аддона и встраивание в Synth (addon UI embed)

Аддон может отдать Synth собственные **UI-панели**: они открываются вкладками
`addon-panel` в рабочей области Synth, а UI аддона раздаётся **через прокси
Synth** — свой origin и собственный логин аддону не нужны.

Панель встраивается в `iframe` с атрибутом
`sandbox="allow-scripts allow-forms allow-popups allow-modals allow-downloads"`
— **без** `allow-same-origin`. У документа аддона поэтому **opaque origin**
(`window.location.origin === 'null'`), а запросы из панели — **cross-origin**
(нужен панельный токен и CORS, см. «Запросы из sandboxed-панели» ниже).

#### Манифест: `provides.ui`

```json
"provides": {
  "ui": {
    "basePath": "/",
    "singleTab": true,
    "panels": [
      { "id": "catalog", "title": "Каталог", "icon": "file-list", "path": "/", "scope": "global" },
      { "id": "drafts", "title": "Черновики", "path": "/#/drafts", "scope": "project" }
    ]
  }
}
```

| Поле | Смысл |
|---|---|
| `provides.ui.basePath` | Путь монтирования UI аддона на его хосте (по умолчанию `/`): прокси Synth форвардит `<basePath>/<остаток пути>` в `uiBaseUrl` аддона |
| `provides.ui.panels[].id` | id панели: kebab-case (`a-z`, `0-9`, дефис), уникален в паке |
| `provides.ui.panels[].title` | Подпись вкладки |
| `provides.ui.panels[].icon` | Необязательно: имя иконки из реестра Synth либо SVG-путь внутри пака |
| `provides.ui.panels[].path` | Путь внутри UI аддона (от `/`, без `..`, `//` и пробелов), например `/#/drafts` |
| `provides.ui.panels[].scope` | `global` \| `project` \| `session` — какие id контекста получает панель (`projectId` — для `project`/`session`, `sessionId` — только для `session`) |
| `provides.ui.singleTab` | Opt-in, по умолчанию `false`. `true` — Synth показывает **одну кнопку** аддона на рейке и держит **одну вкладку** `addon-<pack>`: панели становятся точками входа/маршрутами внутри одной вкладки, переход на другую панель меняет `addonPanelId` вкладки и перезагружает iframe по её `path`. `false` — вкладка на каждую панель (`addon-<pack>-<panel>`) |

- В манифесте задаются только `basePath` и `panels[].path`; **`uiBaseUrl`** (адрес, по
  которому реально работает UI аддона) — **не в манифесте**: это поле записи пака
  в Synth, его задаёт **ADMIN** (`PUT /api/v2/packs/:name/ui-base-url` или поле
  `uiBaseUrl` при установке пака). Один и тот же образ может быть подключён в
  нескольких инстансах с разными `uiBaseUrl`.
- Все URL страницы (ассеты, API-запросы, ссылки, редиректы) стройте **от
  публичного префикса** — `X-Synth-Base` (он же `base` из `synth:context`), а не
  от корня `/`: под прокси UI живёт по префиксу, в `standalone` — от своего
  корня.

#### Раздача UI: прокси Synth

UI аддона раздаётся по префиксу `/api/v2/addons/<name>/ui/*` (origin Synth,
`requireAuth` — cookie сессии Synth или панельный токен). **Начальный документ и
статика** (HTML, JS, CSS, иконки) грузятся по URL прокси как навигация/подресурсы
— с cookie сессии Synth, как раньше. А **`fetch()`/`XHR` из панели** идут уже
cross-origin (opaque origin → `Origin: null`) и без cookie: с панельным токеном в
`Authorization: Bearer <panel token>` и `credentials: 'omit'` (см. ниже). Аддон
**не** выставляет `X-Frame-Options` и не ставит собственных cookie.

Заголовки, которые прокси Synth **добавляет** к запросу в аддон:

| Заголовок | Смысл |
|---|---|
| `X-Synth-Proxy` | Всегда `1` — признак «запрос пришёл через прокси Synth» |
| `X-Synth-User` | Пользователь Synth (`username`/`id`) |
| `X-Synth-Roles` | Роли пользователя Synth (по ним аддон может выбирать уровень доступа, например `editor` / `viewer`) |
| `X-Synth-Theme` | Тема Synth: `light` \| `dark` |
| `X-Synth-Base` | Публичный префикс прокси, например `/api/v2/addons/<name>/ui` (без хвостового `/`) |

Клиентские `Cookie`, `Authorization`, `Origin`, `Referer`, `Host` прокси **снимает**
(вместо клиентского `Authorization` аддону может прийти `Bearer`-токен пака).

Принимайте `X-Synth-*` **только** вместе с `X-Synth-Proxy: 1`; без него заголовки
игнорируйте (fail-closed) — иначе их подделает прямой запрос мимо прокси.

#### URL iframe

```text
<prefix>/<panel.path>?embed=1&theme=<light|dark>&device=<phone|tablet|desktop>[&projectId=<id>][&sessionId=<id>]
```

- `<prefix>` — префикс прокси (`/api/v2/addons/<name>/ui`), `panel.path` — из
  манифеста (`projectId`/`sessionId` — по `scope` панели);
- **`embed=1` — лишь подсказка для первой отрисовки** (например, «не рисовать
  свой вход»), а **не доказательство встроенности**: тот же URL открывается в
  новой вкладке. Настоящий признак встроенности — handshake моста (ниже).

#### Мост `postMessage` v1

| Сообщение | Направление | Поля |
|---|---|---|
| `synth:hello` | iframe → parent | `{ protocol: 1 }` — панель загрузилась и готова |
| `synth:context` | parent → iframe | `{ host: 'synth', embedded: true, base, hostVersion?, theme, locale, device, projectId?, sessionId?, token? }` |
| `synth:theme` | parent → iframe | `{ theme }` — смена темы вживую |
| `synth:toast` | iframe → parent | `{ text, level }` |
| `synth:navigate` | iframe → parent | `{ kind: 'session' \| 'file' \| 'tab' \| 'project', id?, path? }` |
| `synth:openExternal` | iframe → parent | `{ url }` — только `http(s)` |
| `synth:resize` | iframe → parent | `{ height }` |

Правила протокола:

- **`synth:hello`** — после загрузки; `targetOrigin` — origin Synth
  (`window.location.origin`), а в sandboxed-документе (opaque origin `'null'`
  адресовать нельзя — `postMessage` бросит `SyntaxError`) — `'*'`:
  `var target = origin === 'null' ? '*' : origin; window.parent.postMessage({ type: 'synth:hello', protocol: 1 }, target);`.
  `'*'` здесь безопасен: получатель проверяет `event.source === iframe.contentWindow`,
  а чужое окно подставить свой `window.parent` не может; в `'*'` не уходят ни
  токен, ни данные пользователя — hello — лишь факт готовности.
- **`synth:context`** — ответ Synth на `synth:hello`: `theme` — `light` \| `dark`,
  `locale` — локаль Synth, `device` — `phone` \| `tablet` \| `desktop`,
  `projectId`/`sessionId` — по `scope` панели, `base` — префикс прокси (например
  `/api/v2/addons/<name>/ui`, **без** хвостового `/`), `host: 'synth'` и
  `embedded: true` — признак хоста, `hostVersion` — версия Synth (необязательно),
  **`token`** — короткоживущий (1 ч) **панельный токен** (строка; необязательное
  поле). `synth:context` **может прийти несколько раз** — при продлении токена
  хост присылает новый контекст с новым `token`: сохраняйте токен на **каждом**
  `synth:context` (перезаписывайте). Поля `host`/`embedded`/`base`/`hostVersion`/`token`
  добавлены аддитивно (v1): неизвестные поля игнорируйте.
- **`synth:theme`** — приходит при смене темы в UI Synth вживую (только после
  `synth:hello`); перезагружать iframe для смены темы не нужно.
- **Проверки на стороне аддона:** принимать сообщение только при
  `event.source === window.parent`; **плюс** сверка origin — когда он не opaque:
  `if (window.location.origin !== 'null' && event.origin !== window.location.origin) return;`
  (в sandboxed-панели origin документа — `'null'`, а `event.origin` у сообщения от
  родителя — его настоящий origin, поэтому сверка с `window.location.origin` там
  невозможна; остаётся `event.source === window.parent`, подделать его нельзя).
  На стороне Synth — `event.source === iframe.contentWindow` **и**
  (`event.origin === 'null'` для sandboxed-панели **или** `event.origin === window.location.origin`).
  Неизвестный/невалидный формат — молча
  игнорировать.
- Протокол v1 — без capability-системы; расширение **аддитивно**: новые
  сообщения/поля не ломают существующих (неизвестное — не ошибка).

#### Запросы из sandboxed-панели: панельный токен, `Authorization`, CORS

В `embedded` (sandbox-iframe, opaque origin) документ аддона **не имеет** cookie
сессии Synth и не может их получить (`credentials: 'omit'`): запросы к прокси идут
**cross-origin** с `Origin: null`. Учётка — **панельный токен** из
`synth:context.token`:

| Что | Как |
|---|---|
| Токен | `synth:context.token` (строка, живёт 1 ч); хост продлевает его новым `synth:context` — сохраняйте на каждом |
| Заголовок запроса | `Authorization: Bearer <token>` (только к своему префиксу прокси `<base>/…`) |
| Cookie | `credentials: 'omit'` — без cookie (они всё равно не уйдут: документ cross-origin) |
| Ответ прокси | CORS: `Access-Control-Allow-Origin: null`, включая preflight `OPTIONS` на `Authorization`/`Content-Type` |
| Без токена | `standalone`/`hosted` (новая вкладка, same-origin с Synth) — токена нет, обычный `fetch` с cookie, никаких изменений |

Пример хелпера (держите токен в переменной и обновляйте его в обработчике
`synth:context`):

```js
var panelToken = '';
function synthFetch(input, init) {
  if (!panelToken) return fetch(input, init);           // standalone/hosted: cookie как раньше
  var opts = Object.assign({}, init || {});
  var headers = new Headers(opts.headers || {});
  headers.set('Authorization', 'Bearer ' + panelToken);
  opts.headers = headers;
  opts.credentials = 'omit';
  return fetch(input, opts);
}

// в обработчике message:
if (data.type === 'synth:context' && typeof data.token === 'string' && data.token) panelToken = data.token;
```

- Адрес запроса — всегда от публичного префикса `<base>/…` (`X-Synth-Base`/`base`), а не `/…`.
- Не копируйте токен в URL (`?token=`) и не кладите в `localStorage` (в sandboxed-документе он и так недоступен).
- Срок жизни токена — 1 ч; на `401` обновите состояние от хоста (новый `synth:context` придёт сам), а не показывайте свой вход.

#### Три состояния окружения аддона

| Состояние | Признак | Что делает аддон |
|---|---|---|
| `standalone` | Автономный запуск (свой домен/корень, родителя нет) | Свой вход, своя тема |
| `hosted` | Через прокси Synth, но **не** в iframe UI Synth (новая вкладка; родителя нет или handshake не состоялся) | Свой вход **не показываем**, при `401` — «нет доступа из Synth»; темы/Synth-хрома нет; документ same-origin с Synth — запросы с cookie, без токена |
| `embedded` | iframe в UI Synth, получен `synth:context` (handshake) | Тема/локаль/устройство/контекст (`projectId`, `sessionId`) из моста, `synth:theme` вживую, тосты/навигация — в Synth; запросы — `synthFetch` с панельным токеном (`Authorization` + `credentials: 'omit'`) |

- До получения `synth:context` (таймаут ~2 с) аддон считается `hosted`;
  `embedded` — **только** после handshake.
- Состояние удобно выставлять атрибутами на `<html>`: `data-synth-host="1"` (за
  прокси Synth — `hosted` или `embedded`), `data-synth-embedded="1"` (handshake
  прошёл), `data-theme` (`light` \| `dark`). Скрытие своего входного экрана — по
  селектору `[data-synth-host="1"]`.

#### Пример: мост без зависимостей

```html
<script>
(function () {
  var root = document.documentElement;
  var EMBED_TIMEOUT_MS = 2000;
  var inFrame = window.parent !== window;
  // В sandboxed-iframe (без allow-same-origin) origin документа — opaque, 'null'.
  var origin = window.location.origin;
  var opaque = !origin || origin === 'null';
  // Родителю: свой origin, а для opaque — '*' (адресовать 'null' нельзя;
  // родитель проверяет event.source === iframe.contentWindow).
  var target = opaque ? '*' : origin;
  var panelToken = '';

  function setState(state) {
    root.setAttribute('data-synth-host', state === 'standalone' ? '0' : '1');
    root.setAttribute('data-synth-embedded', state === 'embedded' ? '1' : '0');
  }
  function applyTheme(theme) {
    if (theme !== 'light' && theme !== 'dark') return;
    root.setAttribute('data-theme', theme);
  }
  // Запросы к своему префиксу прокси: в embedded — с панельным токеном и без cookie.
  function synthFetch(input, init) {
    if (!panelToken) return fetch(input, init);
    var opts = Object.assign({}, init || {});
    var headers = new Headers(opts.headers || {});
    headers.set('Authorization', 'Bearer ' + panelToken);
    opts.headers = headers;
    opts.credentials = 'omit';
    return fetch(input, opts);
  }

  // `embed=1` в query — подсказка первой отрисовки, не доказательство встроенности.
  var hinted = new URLSearchParams(window.location.search).get('embed') === '1';
  setState(inFrame || hinted ? 'hosted' : 'standalone');

  // Родителя нет — моста нет: standalone или hosted в отдельной вкладке.
  if (!inFrame) return;

  // До `synth:context` считаем себя `hosted`; embedded — только после handshake.
  var timer = setTimeout(function () { setState('hosted'); }, EMBED_TIMEOUT_MS);

  window.addEventListener('message', function (event) {
    // Доверяем только родителю; origin сверяем, когда он известен (не opaque).
    if (event.source !== window.parent) return;
    if (!opaque && event.origin !== origin) return;
    var data = event.data || {};
    if (data.type === 'synth:context') {
      clearTimeout(timer);
      setState('embedded');
      applyTheme(data.theme);
      // Панельный токен (короткоживущий): сохраняем на КАЖДОМ synth:context —
      // хост присылает новый контекст при продлении.
      if (typeof data.token === 'string' && data.token) panelToken = data.token;
      // data.base — префикс прокси; data.locale, data.device, data.projectId, data.sessionId
      return;
    }
    if (data.type === 'synth:theme') applyTheme(data.theme);
  });

  // Готовность: Synth ответит `synth:context`.
  window.parent.postMessage({ type: 'synth:hello', protocol: 1 }, target);
})();
</script>
```

Отправка в Synth — только в состоянии `embedded` (и тем же `target`, что и
`synth:hello`: `'*'` в sandboxed-панели, свой origin в обычном iframe):

```js
window.parent.postMessage({ type: 'synth:toast', text: 'Сохранено', level: 'success' }, target);
window.parent.postMessage({ type: 'synth:navigate', kind: 'session', id: sessionId }, target);
```

### 4.3 Три вида аддонов

`provides` и `service.enabled` в чарте задают три валидных конфигурации:

| Вид | `provides` | `service.enabled` | Что разворачивается |
|---|---|---|---|
| **Сервис + MCP + скиллы** | `mcp` + `skills` | `true` | Deployment + Service (+ MCP-порт) + hook-Job установки |
| **Только MCP / только скиллы** | только `mcp` или только `skills` | `false` | только hook-Job установки (сервис не нужен) |
| **Ничего декларативного** | отсутствует | `false` | ничего (чарт-заготовка/только образ) |

Аддон **без сервиса** — полноценная конфигурация: ресурсы ставит hook-Job, а
Deployment/Service/PVC/Ingress не рендерятся. Если у аддона нет и образа, файлы
скиллов передаются через ConfigMap (`autoInstall.skillsFromConfigMap`), а
инсталлятор — через ConfigMap (`autoInstall.scriptConfigMap`); подробности —
[deployment.md](./deployment.md).

`provides.ui` на вид аддона не влияет: UI раздаётся сервисом аддона (или любым
хостингом по `uiBaseUrl`) и проксируется Synth — отдельных ресурсов чарта
панели не требуют.


---

## 5. Структура репозитория

Шаблон — pnpm-воркспейс из **двух пакетов** с явным примером обеих ролей:
**сервис** (`apps/*` — запускается) и **библиотека** (`packages/*` — импортируется
сервисом).

```text
synth-addon-template/
├── synth.pack                  # манифест add-on'а (kind/host/contracts/provides)
├── package.json                # private, type:module, pnpm-скрипты
├── pnpm-workspace.yaml         # apps/*, packages/*
├── tsconfig.base.json          # общий strict-TS конфиг
├── tsconfig.json               # project-references на пакеты
├── apps/
│   └── example/                # СЕРВИС (роль «app»): запускается, имеет bin
│       └── src/
│           ├── index.ts        # bin: HTTP (Hono) + --mcp (stdio) / --http (MCP HTTP) + --help
│           ├── config.ts       # envOr: CLI > env > секрет-файл > дефолт
│           ├── server.ts       # GET /health + примеры роутов (echo/fetch), auth, монтаж /mcp
│           ├── mcp.ts          # MCP: stdio (тул example_ping) и Streamable HTTP
│           └── file-store.ts   # JSON FileStore (tmp → rename, AD-005)
├── packages/
│   └── example-lib/            # БИБЛИОТЕКА (роль «lib»): не запускается
│       └── src/
│           ├── index.ts        # публичный API пакета
│           └── egress.ts       # createProxyAgent/requestJson (socks/http, AD-088)
├── skills/example/SKILL.md     # скилл формата AD-046
├── scripts/
│   └── install-into-synth.mjs  # референсный инсталлятор ресурсов (provides) в Synth
├── examples/
│   ├── secret.yaml             # пример Secret сервиса (обычный манифест, не Helm)
│   └── installer-secret.yaml   # пример Secret с installer-ключом (autoInstall)
├── docker/Dockerfile           # multi-stage образ сервиса (node:22-alpine)
├── docker-compose.yml          # локальный запуск сервиса + volume для data
├── charts/synth-addon/         # Helm-чарт (k8s + autoInstall hook-Job + NOTES.txt)
│   └── templates/install-job.yaml          # hook-Job авто-установки
│   └── templates/install-skills-configmap.yaml  # скиллы без образа
├── docs/contract.md            # этот документ (канонический источник)
├── docs/configuration.md       # конфигурация и секреты
├── docs/deployment.md          # docker/compose/K8s/Helm/авто-установка
├── README.md
└── AGENTS.md
```

Роли каталогов:

| Каталог | Назначение |
|---|---|
| `apps/*` | Запускаемые сервисы (HTTP/MCP). Каждый сервис — отдельный пакет с `bin` |
| `packages/*` | Переиспользуемые библиотеки между сервисами (клиенты, домен, утилиты). Не запускаются, импортируются через `workspace:*` |
| `skills/*` | Скиллы формата AD-046 (`SKILL.md` + supporting-файлы) — контент для агента |
| `scripts/*` | Инсталлятор ресурсов (`provides`) в инстанс Synth — референсная реализация |
| `examples/` | Примеры манифестов (Secret и т. п.) — вне Helm-шаблонов |
| `docker/` | Dockerfile(ы) сервисов |
| `charts/` | Helm-чарт(ы) сервисов (+ hook-Job авто-установки) |
| `docs/` | Контракт, конфигурация, деплой |

Слои зависимостей: `packages/*` **не импортируют** из `apps/*`; приложения
импортируют пакеты, но не наоборот. Между пакетами — workspace-зависимости
(`"@itphx/synth-addon-example-lib": "workspace:*"`).

---

## 6. Чек-лист готовности add-on'а

Перед выпуском add-on'а проверьте:

- [ ] **Health.** `GET /health` отвечает `200` без auth, JSON `{status, version}`.
- [ ] **Конфиг.** Приоритет CLI > env > секрет-файл > дефолт; пустая строка = нет
      значения (`envOr`); все секреты читаются из env/файла, не хардкодятся.
- [ ] **Секреты.** Секретов нет в коде, образе и логах; в Helm —
      `existingSecret`/Secret, не значения в `values.yaml`.
- [ ] **Идемпотентность.** Входные события дедуплицируются; в
      `POST /api/v2/events` передаётся стабильный `dedupKey`.
- [ ] **Dry-run.** Без токенов внешней системы сервис стартует и работает в
      dry-run, не делая сетевых вызовов.
- [ ] **Логи.** Префикс сервиса, русские сообщения, единый формат ошибок
      `{error:{code,message}}`, без секретов.
- [ ] **Docker.** `docker/Dockerfile` собирается (multi-stage); образ запускает
      сервис и слушает ожидаемый порт.
- [ ] **Compose/Helm.** `docker-compose.yml`, `charts/synth-addon`
      (`helm lint` + `helm template` зелёные).
- [ ] **`provides`.** Ресурсы аддона описаны в `synth.pack` (`provides.mcp` /
      `provides.skills` / `provides.ui`) или явно отсутствуют; имена совпадают с
      реальными (имя MCP-сервера в реестре, имена скиллов), `path` MCP совпадает с
      маршрутом сервиса.
- [ ] **UI-панели (если есть).** `provides.ui` объявлен (`basePath`, `panels[]`,
      при необходимости `singleTab`); UI работает от публичного префикса
      (`X-Synth-Base`/`base`), не выставляет `X-Frame-Options` и не ставит своих
      cookie, не показывает свой вход в `hosted`/`embedded`, реализует handshake
      моста (`synth:hello` → `synth:context` → `synth:theme`) и не считает
      `embed=1` доказательством встроенности. **Sandbox-iframe:** `synth:hello`
      с `targetOrigin: '*'` при opaque origin, приём сообщений по
      `event.source === window.parent`, все `fetch()` — через хелпер с
      `Authorization: Bearer <token>` из `synth:context.token` и
      `credentials: 'omit'` (без токена — обычный `fetch`), токен обновляется на
      каждом `synth:context`.
- [ ] **Авто-установка.** `helm template` для своего вида аддона (сервис+MCP+
      скиллы / без сервиса / только скиллы) рендерится без ошибок; hook-Job
      идемпотентен (повторный запуск не плодит дубликаты, инсталлятор
      проверен с `--dry-run`); installer-ключ лежит в Secret, не в values.
- [ ] **README/AGENTS.** Описаны назначение, команды, конфиг и границы.
- [ ] **Совместимость.** Заполнены `synth.pack` (`host`, `contracts`, semver);
      диапазоны соответствуют реально используемым контрактам.
- [ ] **Сборка/тесты.** `pnpm build && pnpm typecheck && pnpm lint && pnpm test`
      зелёные; есть тесты на health, конфиг, хранилище и egress-слой.
