# serverplace examples

Compose-файлы и конфиги из статей [serverplace.ru](https://serverplace.ru). Каждый пример запущен перед публикацией, версии образов зафиксированы, дата проверки указана в README папки.

| Пример | Что внутри | Статья |
|---|---|---|
| [`docker-compose/`](docker-compose/) | nginx, Adminer и PostgreSQL в двух сетях, healthcheck, том для базы | [Docker Compose: compose.yml и команды](https://serverplace.ru/docker/docker-compose/) |
| [`n8n/`](n8n/) | n8n с PostgreSQL 18 и task runner, HTTPS через Caddy | [n8n на своём сервере](https://serverplace.ru/self-hosted/n8n/) |

## Как пользоваться

```bash
git clone https://github.com/serverplace-ru/examples.git
cd examples/<пример>
cp .env.example .env   # впишите свои пароли
docker compose up -d
```

Файл `.env` с паролями в репозиторий не попадает (он в `.gitignore`). Подробности, вывод команд и типичные ошибки — в статье к каждому примеру.

## Лицензия

[MIT](LICENSE).
