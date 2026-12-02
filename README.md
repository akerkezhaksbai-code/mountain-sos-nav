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

## Талаптар (UI үшін нөмірленген)
Т1 — демо пайдаланушыны таңдау; Т2 — басты бет және GPS; Т3 — офлайн карталар; Т4 — SOS жіберу; Т5 — SOS мәртебесін көру; Т6 — байланыс қатесі және валидация. Нөмірлер бұрынғы UI кестесінен сақталды.

## Интерфейс
[Навигация PNG](docs/ui/navigation.png) · [Draw.io](docs/ui/navigation.drawio) · [Бағалау](docs/ui/evaluation.md)

| Экран | Талап | Кесте және бағандар |
|---|---|---|
| [01-login](docs/ui/screens/01-login.png) ([drawio](docs/ui/screens/01-login.drawio)) | Т1 | users.user_id, phone, full_name, role_name |
| [02-home](docs/ui/screens/02-home.png) ([drawio](docs/ui/screens/02-home.drawio)) | Т2 | users.full_name, role_name; sos_requests.latitude, longitude (демо GPS) |
| [03-maps-list](docs/ui/screens/03-maps-list.png) ([drawio](docs/ui/screens/03-maps-list.drawio)) | Т3 | offline_maps.map_id, region_name, route_title, difficulty_level, size_mb; map_assignments.user_id, map_id, status |
| [04-sos-form](docs/ui/screens/04-sos-form.png) ([drawio](docs/ui/screens/04-sos-form.drawio)) | Т4 | sos_requests.user_id, map_id, latitude, longitude, delivery_mode, status (авто); sos_id (SERIAL) |
| [05-sos-status](docs/ui/screens/05-sos-status.png) ([drawio](docs/ui/screens/05-sos-status.drawio)) | Т5 | sos_requests.sos_id, user_id, latitude, longitude, delivery_mode, status; users.full_name |
| [06-error-state](docs/ui/screens/06-error-state.png) ([drawio](docs/ui/screens/06-error-state.drawio)) | Т6 | sos_requests.latitude, longitude, delivery_mode, status |

### Түстер (5)
| HEX | Қолданылуы |
|---|---|
| #1E3A8A | Жіберілді, навигация |
| #F59E0B | Кезекте тұр, Кэште сақталды, офлайн ескерту |
| #16A34A | Қабылданды, Жүктелді, Расталды |
| #334155 | Жабылды, мәтін, валидация |
| #FFFFFF | Фон |

Карталар Ақеркенің тағайындаулары бойынша көрсетіледі. Тағайындалмаған — интерфейс белгісі, SQL мәртебесі емес. Кіру — демо профиль таңдау, себебі schema.sql құпиясөзді сақтамайды. Sequence alt: байланыс жоқ болса жергілікті кезекке сақталады. Валидация жіберуге дейін орындалады. Диспетчер және әкімші интерфейстері бұл алты экранға кірмейді.
