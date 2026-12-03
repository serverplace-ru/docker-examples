# Docker Compose: nginx + Adminer + PostgreSQL

Пример из статьи [Docker Compose: что это, compose.yml и команды на проверенном примере](https://serverplace.ru/docker/docker-compose/).

- `web`: nginx, наружу открыт только он (порт из `WEB_PORT`, по умолчанию 18080);
- `adminer`: веб-интерфейс к базе, открывается через nginx по адресу `/adminer/`;
- `db`: PostgreSQL, данные в именованном томе `pgdata`, наружу не открыт.

```bash
cp .env.example .env   # задайте POSTGRES_PASSWORD
docker compose config -q
docker compose up -d --wait
docker compose ps
```

Остановить без потери данных: `docker compose down`. Команда `docker compose down -v` удалит и том с базой.

Проверено 2 и 3 декабря 2026: Docker Compose 5.5.0 (arm64) и 5.8.1 (x86_64, Ubuntu 24.04.5), `nginx:1.28-alpine`, `adminer:5.4.1`, `postgres:17.6-alpine`.
