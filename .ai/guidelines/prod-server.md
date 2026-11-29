# Боевой сервер

- one-market работает на сервере `one-market` (имя сервера в server-kit совпадает с именем проекта; других проектов на нём нет): алиас `one-market-prod`, пользователь `developer`, проект в `~/one-market`.
- Деплой: `server-kit job one-market one-market-deploy -- 'cd ~/one-market && make deploy'`, затем `server-kit job-wait one-market <задание>`. Отката нет: команды отката не существует. Состояние (только чтение): `ssh one-market-prod 'cd ~/one-market && make deploy-status'`.
- Нагрузка: `server-status one-market` (раздел проекта `[one-market]`). Ошибки приложения: `server-kit logs one-market --errors` — вывод контейнеров one-market `app`, `queue` и `scheduler` (`docs/deployment.md`, «Доступ к серверу»).
- Стек — Docker Compose проект `one-market` из `docker-compose.yml` (Octane на FrankenPHP, очередь, планировщик, MariaDB, Redis), приложение на порту 8500 (на всех адресах сервера); MariaDB наружу не публикуется. `make deploy` пересобирает и пересоздаёт стек на месте, приложение при этом коротко недоступно. Команды, которые меняют стек, идут по одной: если занято, команда сразу отказывает и называет, что уже идёт, — не повторять её в цикле и не останавливать ту команду без просьбы владельца (`docs/deployment.md`, «Одна команда за раз»). `make import` в production отказывает; `make import-media` заменяет боевые файлы — только по просьбе владельца.
- Перед приложением — nginx хоста: `/etc/nginx/sites-available/one-market.kz.conf` ведёт на `127.0.0.1:8500`; сертификат Let's Encrypt продлевается по webroot `/var/www/letsencrypt`. Перезапуск Docker и перезагрузка сервера останавливают приложение.
- Переезд: `docs/deployment.md`, раздел «Перенос на другой сервер».
- Доступ — по общему правилу «Боевые серверы» и инструкции server-kit (`server-kit help`).
