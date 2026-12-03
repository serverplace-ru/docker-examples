# docker-examples

Docker и Docker Compose: проверенные примеры из статей [serverplace.ru](https://serverplace.ru/docker/). Каждый пример запущен перед публикацией, версии образов зафиксированы, дата проверки указана в README папки.

| Пример | Что внутри | Статья |
|---|---|---|
| [`docker-compose/`](docker-compose/) | nginx, Adminer и PostgreSQL в двух сетях, healthcheck, том для базы | [Docker Compose: что это, compose.yml и команды](https://serverplace.ru/docker/docker-compose/) |

## Архитектура

```
Браузер
   |  http://<сервер>:18080   (WEB_PORT)
   v
web (nginx) ─────────── сеть frontend
   |  /adminer/  ->  http://adminer:8080
   v
adminer ─────────────── сети frontend и backend
   |  db:5432
   v
db (PostgreSQL) ─────── сеть backend, наружу не открыт
   └── том pgdata
```

## Как пользоваться

```bash
git clone https://github.com/serverplace-ru/docker-examples.git
cd docker-examples/docker-compose
cp .env.example .env   # впишите свой пароль
docker compose up -d --wait
```

Файл `.env` с паролями в репозиторий не попадает (он в `.gitignore`).

## Другие репозитории

- [self-hosted-examples](https://github.com/serverplace-ru/self-hosted-examples): свои сервисы на сервере (n8n, Nextcloud).

## Лицензия

[MIT](LICENSE).
