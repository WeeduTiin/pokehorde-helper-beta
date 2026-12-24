# Privacy Policy — PokéHorde Helper

_Last updated: 2026-12-25 (v1.5.1)_ · Hosted URL: `https://pokehorde-dps-relay.pokehordehelper.workers.dev/privacy`

## English

### 1. What the Extension Accesses
PokéHorde Helper operates strictly **read-only** on `https://pokehorde.com/*`. It passively observes WebSocket damage updates (`rh`, `wo`, `rs`, `rc`, `rp`, `rk`), public expedition skill card text (`#scr-exp`), and game rules (`DueloDatos`) solely to compute live DPS, boss weaknesses, and skill breakdowns inside your browser. The Expedition Radar and Elite Spawn Alerts run **100% locally** using deterministic game schedules and map data.

It **never** reads, stores, modifies, or transmits PokéHorde passwords, Firebase tokens, session cookies, email addresses, or private chat messages.

### 2. Local Browser Storage (`chrome.storage.local`)
All settings (`soloMode`, `customName`, `partyCode`, `lang`, `hudScale`, `telemetryOptIn`, HUD position/lock/Mini HUD state), Expedition Radar & Elite Alert preferences (`radarPos`, `radarPillPos`, `radarFavorites`, `eliteAlertJefe`, `eliteAlertRaro`, `eliteAlertSound`), last boss summaries (`lastBossReport`), and public cache entries (`versionCheckCache`, `passivesCache`, `calibrationCache`) stay locally inside your Chrome profile.

### 3. External Network Requests
- **Party Sync (`Online` mode, enabled by default):** When fighting a boss, the extension connects over WebSocket (`wss://pokehorde-dps-relay.pokehordehelper.workers.dev/ws`) to sync room damage totals with other extension users on the same boss / party code. Payload includes only an ephemeral per-install room ID, your configured display name, active Pokémon dex ID, total damage, DPS, and fight state (`fighting` / `ended`). Rooms expire automatically from memory shortly after the fight ends.
- **`Solo` mode:** Disables WebSocket party sync completely so fight totals remain 100% local.
- **Public static data:** Periodically fetches extension update version (`/version`), Expedition passive descriptions (`/passives`), calibration multipliers (`/calibration`), and public Pokémon types/sprites from `pokeapi.co` and `raw.githubusercontent.com/PokeAPI/sprites`.

### 4. Skill Calibration Telemetry (`telemetryOptIn`)
Anonymous combat calibration telemetry is **enabled by default** (`true`) with clear disclosure in the popup and can be turned **OFF in 1 click** at any time.
- When active, after a boss fight ends, the extension sends one anonymous JSON summary to `/telemetry` containing: boss dex/level, Pokémon species/move slots, hit timing offsets, and per-slot damage totals.
- It **never** sends your trainer name, party code, room ID, PokéHorde account info, or IP tracking identifiers.
- Telemetry rows are stored in a circular SQLite buffer capped at **1,500 entries** (oldest records are automatically deleted as new ones arrive) and exported only by the extension maintainer via an encrypted token (`TELEMETRY_TOKEN`) to tune shared calibration constants.

---

## Русский

### 1. Какие данные считывает расширение
PokéHorde Helper работает строго в режиме **чтения (`read-only`)** на `https://pokehorde.com/*`. Оно пассивно считывает пакеты боя (`rh`, `wo`, `rs`, `rc`, `rp`, `rk`), карточки приёмов (`#scr-exp`) и таблицы `DueloDatos`, чтобы локально в браузере считать DPS, слабости босса и разбивку по навыкам. Радар Экспедиции и уведомления об элитках работают **полностью локально** по детерминированным формулам игры.

Расширение **никогда** не читает, не сохраняет и не отправляет пароли PokéHorde, Firebase-токены, cookie-файлы, почту или личные сообщения.

### 2. Локальное хранилище (`chrome.storage.local`)
Настройки (`soloMode`, `customName`, `partyCode`, `lang`, `hudScale`, `telemetryOptIn`, позиция/блокировка/режим Mini HUD), настройки Радара и уведомлений (`radarPos`, `radarPillPos`, `radarFavorites`, `eliteAlertJefe`, `eliteAlertRaro`, `eliteAlertSound`), отчёт последнего босса (`lastBossReport`) и кеш версий/пассивок/калибровки хранятся локально в вашем браузере.

### 3. Сетевые запросы
- **Синхронизация в группе (`Онлайн`):** во время боя с боссом расширение подключается к WebSocket (`wss://pokehorde-dps-relay.pokehordehelper.workers.dev/ws`) для обмена общим уроном с союзниками. Передаются только временный ID сессии, отображаемое имя, номер покедекса, урон, DPS и статус боя.
- **Режим `Соло`:** полностью отключает отправку урона и ников на сервер.
- **Публичные справочники:** расширение запрашивает актуальную версию (`/version`), описания пассивок (`/passives`), таблицу калибровки (`/calibration`), а также типы и спрайты покемонов с `pokeapi.co` и `raw.githubusercontent.com/PokeAPI/sprites`.

### 4. Телеметрия калибровки навыков (`telemetryOptIn`)
Анонимная отправка статистики навыков **включена по умолчанию** (`true`) с явным уведомлением в меню расширения и **отключается в 1 клик** в любой момент.
- Когда опция включена, после боя на `/telemetry` отправляется анонимный слепок таймингов и урона скиллов (без ника игрока, кода группы и учётных данных).
- Сервер хранит кольцевой буфер максимум на **1 500 записей** (старые автоматически перезаписываются) исключительно для уточнения формул калибровки.
