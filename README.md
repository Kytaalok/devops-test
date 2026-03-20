## Effective Mobile DevOps Test Task

Простой backend-сервис на Python работает внутри Docker-сети, а `nginx` принимает запросы на `80` порту и проксирует их в backend.

### Структура проекта

```text
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── .gitignore
└── README.md
```

### Используемые технологии

- Docker
- Docker Compose
- Nginx (`nginx:1.25-alpine`)
- Python (`python:3.11-slim`)

### Как запустить

1. Убедиться, что Docker запущен.
2. В корне проекта выполнить:

```bash
docker compose up -d --build
```

3. Проверить состояние контейнеров:

```bash
docker compose ps
```

### Как проверить результат

Выполнить:

```bash
curl http://localhost
```

Ожидаемый ответ:

```text
Hello from Effective Mobile!
```

### Остановка проекта

```bash
docker compose down
```

### Как работает схема

```text
Client -> localhost:80 -> nginx (reverse proxy) -> backend:8080 -> "Hello from Effective Mobile!"
```
