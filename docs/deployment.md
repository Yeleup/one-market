# Деплой и боевой сервер

Production — Docker Compose стек `one-market` из `docker-compose.yml` без `docker-compose.override.yml`
на сервере `one-market` (других проектов на нём нет): приложение (`app`, Octane на FrankenPHP), очередь
(`queue`), планировщик (`scheduler`), MariaDB (`db`) и Redis (`redis`); перед приложением — nginx хоста.
Makefile выбирает этот стек сам, по `APP_ENV=production` в `.env` сервера. Код лежит внутри образа,
поэтому `git pull` без пересборки ничего не меняет: новый код выкладывает `make deploy`.

## Доступ к серверу

Общая часть — команды `server-kit`, `server-status`, `harden` и общее правило «Боевые серверы» для
агентов — в репозитории [server-kit](https://github.com/Yeleup/server-kit) (приватный: команды и что
они делают — README, подключение сервера — `docs/new-server.md`, переезд — `docs/migration.md`).
Здесь — то, что относится к one-market.

- **Кто заходит.** Владелец. Агенты (Claude, Codex) — по общему правилу «Боевые серверы», которое им
  ставит `server-kit install`; координаторы очереди, исполнители, ревьюеры и задачи по расписанию на
  сервер не ходят. Правило проекта — [.ai/guidelines/prod-server.md](../.ai/guidelines/prod-server.md)
  (оно же в `CLAUDE.md`, `AGENTS.md` и `GEMINI.md`).
- **Как.** Сервер подключён к server-kit под именем `one-market` — тем же, что у проекта: алиас
  `one-market-prod`, пользователь `developer`, проект в `~/one-market` (клон
  `git@github.com:Yeleup/one-market.git`). Адрес сервера есть только в `~/.ssh/config` владельца и в
  настройках server-kit, в репозиторий его не пишут. Технического замка для агентов нет — держит правило.
- **Деплой агентом.** `server-kit job one-market one-market-deploy -- 'cd ~/one-market && make deploy'`,
  затем `server-kit job-wait one-market <задание>` (имя задания печатает `job`). Об успехе агент говорит
  только после кода завершения 0 и проверки, что приложение отвечает. Отката нет: команды отката не
  существует. Состояние — `ssh one-market-prod 'cd ~/one-market && make deploy-status'`, нагрузка —
  `server-status one-market` (раздел проекта `[one-market]`). Владелец может деплоить и сам:
  `cd ~/one-market && make deploy`. Если в это время уже идёт деплой агента (или наоборот), вторая
  команда сразу отказывает ([«Одна команда за раз»](#одна-команда-за-раз)).
- **Лог приложения.** Ошибки — `server-kit logs one-market --errors`: он читает вывод контейнеров
  one-market (stdout и stderr, `docker logs`), в настройках сервера `one-market` в server-kit это
  `app_containers` — `one-market-app-1`, `one-market-queue-1` и `one-market-scheduler-1`. После
  пересоздания контейнера (деплой) прежний вывод Docker пропадает. Сам Laravel пишет лог в файл: каталог
  `storage` проекта смонтирован в контейнеры, лог лежит в `~/one-market/storage/logs/` (`laravel.log`
  или ежедневные `laravel-<дата>.log` — по `LOG_CHANNEL` и `LOG_STACK` в `.env`). Файлы лога server-kit
  читает через `app_log` сервера, `app_containers` — только вывод Docker.
- **Сервер и nginx.** На сервере `one-market` других проектов нет. Перед приложением — nginx хоста:
  `/etc/nginx/sites-available/one-market.kz.conf` ведёт на `127.0.0.1:8500`; сертификат Let's Encrypt
  для `one-market.kz` и `www.one-market.kz` certbot продлевает по webroot `/var/www/letsencrypt`. nginx и
  certbot — часть проекта, server-kit их не трогает. Цели Makefile меняют только свой compose-проект —
  `one-market` (`DOCKER_PROJECT_NAME` в `.env` сервера, контейнеры `one-market-app-1`,
  `one-market-queue-1` и т. д.). Перезапуск Docker и перезагрузка сервера останавливают приложение.
- **Что открыто наружу.** Файрвол ufw пропускает 22, 80 и 443; текущее состояние показывает
  `harden one-market --check`. `docker-compose.yml` публикует только порт приложения
  (`${APP_PORT:-8000}:8000`), и на сервере он опубликован только на localhost: в `.env` сервера
  `APP_PORT=127.0.0.1:8500`. Снаружи приложение недоступно ни по IPv4, ни по IPv6 — до него доходят
  только через nginx, который ходит на `127.0.0.1:8500`. Привязка нужна, потому что порт без адреса
  Docker публикует на всех адресах сервера: по IPv6 его обслуживает docker-proxy, и ufw его закрывает,
  а по IPv4 Docker публикует его мимо ufw, и приложение открывалось бы напрямую, без nginx (server-kit,
  `docs/new-server.md`, «Что server-kit не делает»). MariaDB one-market наружу не публикуется (порт
  базы есть только в `docker-compose.override.yml` локальной разработки).
- **Если ноутбук или его копия попали в чужие руки** — порядок в server-kit, `docs/new-server.md`,
  одноимённый раздел.

## Обычный деплой

```bash
cd ~/one-market && make deploy
```

Порядок:

1. Проверки: команда запущена не из git worktree, в `.env` есть `DOCKER_PROJECT_NAME`, compose-проект
   принадлежит этому каталогу.
2. Блокировка production-стека ([«Одна команда за раз»](#одна-команда-за-раз)) — до `git pull`.
3. `git pull`. Если он не удался, деплой останавливается: ничего не пересобрано.
4. Дальше шаги идут по скачанной версии Makefile: make прочитал Makefile до `git pull`, поэтому
   шаги выполняет новый make, который читает скачанный. Изменение самих шагов действует уже в том
   деплое, который его принёс.
5. `docker compose up -d --build --remove-orphans`: сборка образа, затем пересоздание контейнеров, у
   которых изменились образ или описание, — `app`, `queue`, `scheduler`. Пока пересоздаётся `app`,
   приложение недоступно: деплой идёт с коротким простоем. `db` и `redis` пересоздаются, только если
   изменилось их описание в `docker-compose.yml`. Если сборка упала, контейнеры остаются прежними.
6. `php artisan migrate --force` в контейнере `app`. Миграции идут после запуска нового кода: несколько
   секунд новый код работает со старой схемой базы. Ошибка миграции останавливает деплой — новый код
   уже запущен, `queue:restart` не выполнен.
7. `php artisan queue:restart`: воркеры очереди заканчивают текущее задание и перезапускаются.
8. Блокировка освобождается: после последнего шага, после ошибки любого шага и при обрыве команды.

Если деплой оборвался (Ctrl+C, разрыв связи, ошибка шага), блокировка свободна, как только закончились
процессы команды. Повторный `make deploy` продолжает с того, что осталось: `git pull` не скачает уже
скачанное, `docker compose up` приводит контейнеры к описанию, `migrate` применяет оставшиеся
миграции.

Контейнеры получают весь `.env` сервера (`env_file` в `docker-compose.yml`): новая переменная доходит
до приложения, очереди и планировщика после следующего `make deploy` (или `make up`), без правки
`docker-compose.yml`.

### Команды Makefile в production

| Команда | Что делает | Блокировка |
|---|---|---|
| `make deploy` | деплой, порядок выше | берёт до `git pull`, держит до последнего шага |
| `make deploy-status` | коммит, отставание от ветки, которую приносит `git pull`, правки на сервере, блокировка, контейнеры | не берёт, работает и во время деплоя |
| `make build` | собирает образ и пересоздаёт изменившиеся контейнеры, как шаг 5 деплоя, но без `git pull`, миграций и `queue:restart` | берёт |
| `make up` | запускает стек без сборки; пересоздаёт контейнеры, у которых изменилось описание | берёт |
| `make down` | останавливает и удаляет контейнеры; тома с базой и Redis остаются | берёт |
| `make down-volumes` | то же и удаляет тома — базу и данные Redis | берёт |
| `make restart` | `make down`, затем `make up` | берёт одну на оба шага: между ними другая команда не начнётся |
| `make ps`, `make logs`, `make artisan`, `make shell`, `make octane-status`, `make octane-reload`, `make dump`, `make dump-media` | смотрят на стек или работают в запущенных `app` и `db` | не берёт |
| `make import-media` | заменяет файлы `storage/app` содержимым архива внутри запущенного `app`; в production не отказывает — только по просьбе владельца, как при переезде | не берёт |
| `make import`, `make db-up`, `make test` | в production отказывают | — |

### Одна команда за раз

`make deploy`, `make build`, `make up`, `make down`, `make down-volumes` и `make restart` меняют
production-стек и выполняются по одной: каждая берёт общую блокировку и держит её до конца,
`make deploy` — ещё до `git pull`. Так деплой агента через `server-kit job` и команда владельца из
своего терминала не перемешаются. Если блокировка занята, вторая команда сразу завершается с ошибкой
и ничего не делает — не ждёт и в очередь не встаёт. В ошибке — что уже идёт, его процесс и с какого
времени:

```
error: the production stack is busy: make deploy (pid 12345) since 2026-11-25 14:05:10 +0500. Nothing was done; run the command again when that one has finished
```

Команду повторяют, когда та закончится. `make deploy-status` и остальные цели блокировку не берут и
работают и во время деплоя. `make deploy-status` показывает, занята ли она и кем:

```
commit: 1a2b3c4 2026-11-25 12:00 +0500 <тема коммита>
upstream: origin/master, commits behind: 2, ahead: 0 (fetched just now)
local changes: none
lock: held by make deploy (pid 12345) since 2026-11-25 14:05:10 +0500
containers:
<docker compose ps -a>
```

Ветку, которую приносит `git pull` (`origin/master`), `make deploy-status` скачивает с GitHub в
отдельную ссылку `refs/deploy-status/upstream`: ни `origin/master`, ни `FETCH_HEAD`, ни рабочая копия
от этого не меняются, и `git pull` идущего деплоя не споткнётся о них. Если GitHub отказал или не
ответил за 20 секунд, отставание считается по последнему `git pull`, а в строке сказано почему.
`local changes` — изменённые на сервере файлы из git: с ними `git pull` может отказаться.

Блокировку держит не файл, а процессы команды: сама команда и всё, что она запустила (`git pull`,
`make`, `docker compose`). Ни один из них не меняет стек без блокировки, и она свободна, когда
закончились все. Ctrl+C, закрытый терминал и перезагрузка сервера останавливают команду целиком —
блокировка сразу свободна, снимать её руками не нужно. Если остановить только сам процесс команды
(`kill -9 <pid>`), запущенные им `git pull` или `docker compose` доработают и до своего конца держат
блокировку.

В `.deploy/lock` — строка о команде, которая взяла блокировку последней; сама она ничего не
блокирует. Отказ и `make deploy-status` показывают её, только пока процесс этой команды держит
блокировку. Иначе они перечисляют процессы, которые держат блокировку сейчас:

```
error: the production stack is busy: the lock is held by pid 23456 (git pull); .deploy/lock names make deploy (pid 12345) since 2026-11-25 14:05:10 +0500, which no longer holds it: …
```

Если такой процесс завис, его останавливают по pid из ошибки (`kill <pid>`; агент — только по
просьбе владельца). Когда закончились все перечисленные, блокировка свободна.

Что держать в голове:

- Процессы видны только своему пользователю, поэтому `make` на сервере запускают от `developer` и не
  через `sudo`. Если `.deploy/lock` создала команда от root, команды `developer` отказывают с
  «cannot create .deploy/lock», пока файл не вернут `developer`.
- `.deploy/` нет в git (`.gitignore`) и в образе (`.dockerignore`), `git pull` его не трогает. Пока
  идёт команда, `.deploy/` не удаляют и `git clean -x` на сервере не запускают: новый файл — новая
  блокировка, и вторая команда её получила бы.
- На сервере нужен `flock` (util-linux).

Локально (`APP_ENV` не `production`) и в git worktree блокировки нет: `make build`, `make up`,
`make down`, `make down-volumes` и `make restart` работают без неё. `make deploy` берёт её всегда:
он всегда работает с production-стеком.

## Перенос на другой сервер

Общий порядок — временный ключ server-kit, перенос файлов и порядок переключения — в
`docs/migration.md` [server-kit](https://github.com/Yeleup/server-kit), подключение нового сервера —
в его `docs/new-server.md`. Здесь — шаги one-market. Команды `server-kit` — с ноутбука владельца;
`<новый>` — имя нового сервера в server-kit, как `one-market` у нынешнего сервера.

Команды стека на серверах, кроме целей Makefile, выполняются в одной оболочке после двух строк:
`.env` загружен, compose-файл — тот же, что у Makefile в production (без `-f docker-compose.yml`
compose подключил бы `docker-compose.override.yml` локальной разработки):

```bash
cd ~/one-market && set -a && . ./.env && set +a
prod() { docker compose -p "$DOCKER_PROJECT_NAME" --env-file .env -f docker-compose.yml "$@"; }
```

1. **Новый сервер готов, стек не запущен.** Сервер подключён к server-kit, проект склонирован в
   `~/one-market` под `developer` ключом id_rsa владельца, без новых ключей (README server-kit,
   «Решения владельца»): `git clone git@github.com:Yeleup/one-market.git ~/one-market`. nginx хоста
   перед приложением настроен так же, как на старом (`/etc/nginx/sites-available/one-market.kz.conf` →
   `127.0.0.1:8500`, webroot `/var/www/letsencrypt` для certbot); сертификат, перенесённый со старого
   сервера, годится только до смены DNS (шаг 8). Временный ключ открыт:
   `server-kit transfer one-market <новый> open --path /home/developer/one-market`. Стек на новом сервере
   не запускают до шага 7: воркеры очереди и планировщик не должны работать на двух серверах сразу.
2. **`.env` — целиком и тот же:** `server-kit transfer one-market <новый> pull .env`, затем
   `server-kit job-wait <новый> <задание>`; к шагу 3 переходят только после кода завершения 0. С другим
   `APP_KEY` перестанут читаться зашифрованные cookie и сессии: все пользователи выйдут из панели.
   С `.env` новый сервер получает и ту же привязку порта приложения — `APP_PORT=127.0.0.1:8500`
   ([«Что открыто наружу»](#доступ-к-серверу)): снаружи приложение и на нём доступно только через nginx,
   поэтому nginx нового сервера ходит на `127.0.0.1:8500` (шаг 1). Значения из `.env` в чат не выводят.
3. **Старый сервер: сайт закрыт, приложение и планировщик остановлены, очередь разобрана.** Сайт
   закрывают на nginx (503 для всех доменов; как и почему — общий порядок server-kit). После `reload`
   прежние рабочие процессы nginx дообслуживают уже принятые запросы и только потом завершаются: ждут,
   пока в `ps -C nginx -o pid,args` не останется строк `nginx: worker process is shutting down`.
   Снаружи мимо nginx к `app` не попасть ([«Что открыто наружу»](#доступ-к-серверу)), но, пока он
   работает, он принимает запросы на `127.0.0.1:8500` с самого сервера: закрытый сайт держит только
   запросы через nginx. Поэтому затем `app` останавливают, как и в общем порядке server-kit, — чтобы во
   время дампов и после них запросы к приложению не меняли базу и файлы:
   ```bash
   prod stop -t 90 app
   prod stop scheduler
   prod exec -T queue php artisan queue:monitor "${QUEUE_CONNECTION:-redis}:default"
   ```
   Остановленный `app` не принимает запросов ни через nginx, ни на `127.0.0.1:8500`; на старом сервере
   его больше не запускают — до шага 7 на новом `app` не нужен. По SIGTERM Octane просит FrankenPHP
   остановиться и ждёт ответа до 30 секунд, Docker ждёт контейнер до 90 секунд: запрос, который идёт
   дольше, может прерваться. `queue:monitor` повторяют, пока очередь `default` не опустеет, затем
   `prod stop -t 90 queue`: воркер, который успел взять задание, дорабатывает его.
4. **Старый сервер: финальные дампы.** `make dump` снимает базу в работающем `db`. `make dump-media`
   здесь не годится: он собирает архив внутри работающего `app`, а `app` остановлен. Тот же архив
   собирает одноразовый контейнер `app`: `docker compose run` без `--service-ports` портов сервиса не
   публикует, `storage` смонтирован в нём так же, а `--entrypoint tar` обходит `docker/app/entrypoint.sh`
   (тот при запуске меняет владельца и права в `storage` и выполняет `php artisan optimize`). Архив
   `storage/app` → `docker/db/storage.tar.gz`:
   ```bash
   make dump         # база → docker/db/dump.sql.gz
   set -o pipefail   # ошибка tar — ошибка всей команды
   prod run --rm --no-deps -T --entrypoint tar app -cf - -C /var/www/html \
       --exclude='storage/app/private/livewire-tmp' storage/app | gzip > docker/db/storage.tar.gz
   gzip -t docker/db/storage.tar.gz
   ```
   Дамп базы годен, только если `make dump` завершился с кодом 0: при ошибке экспорта он пишет её в
   stderr, удаляет неполный `docker/db/dump.sql.gz` (или пишет, что удалить его не удалось) и завершается
   с ненулевым кодом — тогда его повторяют.
   Команда архива и `gzip -t` должны завершиться с кодом 0; иначе архив удаляют и повторяют.
   Логи (`storage/logs`) не переносятся. Что лежит в Redis, задаёт `.env` сервера (`CACHE_STORE`,
   `SESSION_DRIVER`, `QUEUE_CONNECTION`; без них compose подставляет Redis, в `.env.example` и
   `.env.docker.example` тоже Redis). На сервере `one-market` в `.env` все три — `database`: сессии,
   кэш и очередь лежат в базе и переезжают с её дампом, поэтому снимок Redis не нужен. Если какая-то
   из них на Redis: кэш соберётся заново, сессии — это входы в панель, при очереди на Redis в нём же
   отложенные задания; нужен ли тогда снимок Redis, решают при переезде (общий порядок — server-kit).
5. **На новый сервер:**
   `server-kit transfer one-market <новый> pull docker/db/dump.sql.gz docker/db/storage.tar.gz`, затем
   `server-kit job-wait <новый> <задание>`.
6. **Новый сервер: только база и Redis, восстановление.** `make import` в production отказывает, поэтому
   база заливается в пустую базу `DB_DATABASE`, которую MariaDB создала при первом запуске тома, а файлы
   распаковываются в каталог проекта (пути архива — `storage/app/…`):
   ```bash
   prod up -d --wait db redis
   gunzip -c docker/db/dump.sql.gz | sed -E 's/DEFINER=`[^`]*`@`[^`]*`//g' \
       | prod exec -T db sh -c 'MYSQL_PWD="$MARIADB_PASSWORD" exec mariadb -u"$MARIADB_USER" "$MARIADB_DATABASE"'
   tar -xzf docker/db/storage.tar.gz
   ```
7. **Новый сервер: первый и единственный запуск всего стека** — `make deploy` (агент — через
   `server-kit job <новый> first-deploy -- 'cd ~/one-market && make deploy'` и `job-wait`). Воркеры и
   планировщик стартуют только здесь. Проверяют, что приложение отвечает.
8. **Переключение DNS.** TTL понижают заранее, по общему порядку server-kit. Сертификат, перенесённый
   со старого сервера, годится только до этого шага: файл продления certbot ссылается на аккаунт ACME
   старого сервера. Поэтому, когда домен уже ведёт на новый сервер, на нём выпускают свой сертификат:
   ```bash
   certbot certonly --webroot -w /var/www/letsencrypt --cert-name one-market.kz \
       -d one-market.kz -d www.one-market.kz
   certbot renew --dry-run --cert-name one-market.kz
   systemctl reload nginx
   certbot certificates --cert-name one-market.kz
   echo | openssl s_client -connect one-market.kz:443 -servername one-market.kz 2>/dev/null \
       | openssl x509 -noout -dates
   ```
   `certbot` и `systemctl` — от root. Если certbot спрашивает, что делать с уже существующим
   сертификатом, выбирают «Renew & replace» (или добавляют к команде `--force-renewal`): «Keep the
   existing certificate» оставит перенесённый сертификат и ссылку на старый аккаунт. `renew --dry-run`
   проверяет, что продление на новом сервере проходит; после `reload` nginx отдаёт новый сертификат —
   срок, который показывает `openssl`, тот же, что у `certbot certificates`.
9. **После переезда:** `server-kit transfer one-market <новый> revoke`; `docker/db/dump.sql.gz` и
   `docker/db/storage.tar.gz` на обоих серверах удаляют — в них данные клиентов и заказов. Каталог
   `.deploy/` не переносится: на новом сервере файл блокировки создаёт первая команда. Логи для
   `server-kit logs` новому серверу задают заново:
   `server-kit set <новый> app_containers=one-market-app-1,one-market-queue-1,one-market-scheduler-1`
   (если на нём есть и другие проекты — под именем проекта, `project.one-market.app_containers=…`, и
   правило называет тогда `server-kit logs <новый> --project one-market --errors`: server-kit,
   `docs/new-server.md`, «Правило и документация проекта»). Если имя `one-market` и алиас
   `one-market-prod` владелец переводит на новый сервер (`server-kit rename <новый> one-market`, старый
   по умолчанию остаётся под `one-market-old`), правило проекта и этот документ имени сервера не
   меняют; если новый сервер остаётся под своим именем, правило проекта и этот документ получают имя
   нового сервера.
