# Контрольная работа № 2

Вариант 4. Flask и Redis под Compose, публикация через Nginx по адресу `https://kv.devops.local`. Порт Gunicorn на сервере доступен только на `127.0.0.1:8004`.

- [Ревизия исходного шаблона](docs/template-review.md)
- [Конфигурация Nginx](config/nginx/kr2)
- [Compose](docker-compose.yml)

Создайте на сервере локальный файл `.env` с правами 600 и сгенерируйте в нём случайный пароль. Затем запустите `docker compose up -d --build`.

```bash
umask 077
if [ ! -e .env ]; then
  printf 'REDIS_PASSWORD=%s\n' "$(openssl rand -hex 24)" > .env
fi
docker compose up -d --build
```

Данные Redis записываются в именованный том `redis_data`. Для пересоздания контейнеров используйте `docker compose down` и `docker compose up -d`; том при такой последовательности сохраняется.
