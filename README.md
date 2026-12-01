# Таулы аймақтарға арналған офлайн навигация және төтенше жағдайларда SOS көмек шақыру жүйесі

Таулы аймақтарда интернет байланысы жоқ немесе әлсіз жағдайда офлайн карталармен бағдарлануға, маршрутпен жүруге және төтенше жағдайда GPS координаттарымен SOS көмек сигналын жіберуге арналған мобильді қосымша.

## Пайдаланушылар
- **Турист / Пайдаланушы:** Офлайн карталар мен маршруттарды жүктейді, GPS арқылы қозғалысты бақылайды, төтенше жағдайда SOS сигналын жібереді.
- **Құтқарушы / Диспетчер:** Келіп түскен SOS сигналдарын және координаттарды қабылдайды, көмек тобын бағыттайды, мәртебені жаңартады.
- **Администратор:** Офлайн карталар мен қауіпті аймақтар базасын жаңартады, пайдаланушы рөлдері мен жүйе параметрлерін басқарады.

## Құжаттама және диаграммалар
- Activity диаграммасы: `docs/analysis/activity-sos-request.drawio` және `docs/analysis/activity-sos-request.png`
- Sequence диаграммасы: `docs/analysis/sequence-sos-request.drawio` және `docs/analysis/sequence-sos-request.png`

### 13-апта: DFD, ERD және деректер қоры
* Контекстік DFD: [dfd-context.png](docs/analysis/dfd-context.png) ([dfd-context.drawio](docs/analysis/dfd-context.drawio))
* 0-деңгей DFD: [dfd-level0.png](docs/analysis/dfd-level0.png) ([dfd-level0.drawio](docs/analysis/dfd-level0.drawio))
* 1-деңгей DFD: [dfd-level1.png](docs/analysis/dfd-level1.png) ([dfd-level1.drawio](docs/analysis/dfd-level1.drawio))
* ERD диаграммасы: [erd.png](docs/database/erd.png) ([erd.drawio](docs/database/erd.drawio))
* SQL схемасы және сұраныстары: [schema.sql](docs/database/schema.sql)
* SQL сұраныстарының нәтижесі: [query-results.png](docs/database/query-results.png)

## Интерфейс

### Навигация диаграммасы және экран макеттері
* Навигация диаграммасы: [navigation.png](docs/ui/navigation.png) ([navigation.drawio](docs/ui/navigation.drawio))
* 01. Кіру экраны: [01-login.png](docs/ui/screens/01-login.png) ([01-login.drawio](docs/ui/screens/01-login.drawio))
* 02. Басты бет: [02-home.png](docs/ui/screens/02-home.png) ([02-home.drawio](docs/ui/screens/02-home.drawio))
* 03. Офлайн карталар тізімі: [03-maps-list.png](docs/ui/screens/03-maps-list.png) ([03-maps-list.drawio](docs/ui/screens/03-maps-list.drawio))
* 04. SOS шақыру формасы: [04-sos-form.png](docs/ui/screens/04-sos-form.png) ([04-sos-form.drawio](docs/ui/screens/04-sos-form.drawio))
* 05. SOS сұраулары мен мәртебесі: [05-sos-status.png](docs/ui/screens/05-sos-status.png) ([05-sos-status.drawio](docs/ui/screens/05-sos-status.drawio))
* 06. Қате хабарламасы экраны: [06-error-state.png](docs/ui/screens/06-error-state.png) ([06-error-state.drawio](docs/ui/screens/06-error-state.drawio))
* Интерфейсті бағалау: [evaluation.md](docs/ui/evaluation.md)

### Түстер кестесі (4 түс)

| Түс атауы | HEX коды | Қолданылуы / `status` мәні |
| :--- | :--- | :--- |
| Қою көк | `#1E3A8A` | Негізгі тақырып және негізгі навигация/әрекет батырмалары |
| Сары | `#F59E0B` | `pending` / күтудегі немесе офлайн кезектегі (`OFFLINE_QUEUE`) күй |
| Жасыл | `#16A34A` | `approved` / расталған немесе белсенді (`ONLINE` / жүктелген) күй |
| Қызыл | `#DC2626` | `rejected` / қабылданбаған күй және қате хабарламалары |

### Сәйкестік кестесі

| Экран | Талап | Кесте және бағандар (`schema.sql` / деректер) |
| :--- | :--- | :--- |
| `01-login` (Кіру) | Т1 | `users` (`phone`, `full_name`, `role`) |
| `02-home` (Басты бет) | Т2 | `offline_maps`, `sos_requests` (байланыс/офлайн күйі және негізгі бөлімдер) |
| `03-maps-list` (Офлайн карталар тізімі) | Т3 | `offline_maps` (`title`, `difficulty`, `size_mb`, `status` — 13-апта `INSERT` деректері) |
| `04-sos-form` (SOS шақыру формасы) | Т4 | `sos_requests` (`user_id`, `map_id`, `latitude`, `longitude`, `delivery_mode` — 12-апта Sequence) |
| `05-sos-status` (SOS сұраулары мен мәртебесі) | Т5 | `sos_requests` / `rescue_dispatches` (`id`, `latitude`, `longitude`, `delivery_mode`, `status`) |
| `06-error-state` (Қате хабарламасы) | Т6 | `sos_requests` тексеруі (`latitude`, `longitude`, `delivery_mode` және Sequence `alt` қате тармағы) |
