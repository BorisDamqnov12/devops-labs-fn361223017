# Runbook

> Fill in every TODO with exact commands. / Попълнете всяко TODO с точни команди.

## Start locally / Локално стартиране

TODO

## Check that it works / Проверка, че работи

TODO: which address do you open and what should you see? / кой адрес отваряте и какво трябва да видите?

## Run the tests / Тестове

TODO

## When something breaks / Когато нещо се счупи

TODO: the first three things you check. / първите три неща, които проверявате.

## Стартиране с Docker

### Изграждане на образа (build)
```bash
docker build -t notes-api:0.3.0 .
```

### Стартиране на контейнера (run)
```bash
docker run -d --name notes-api -p 8000:8000 notes-api:0.3.0
```

### Преглед на логове и статус (logs)
```bash
docker logs -f notes-api
docker inspect --format '{{.State.Health.Status}}' notes-api
```

### Спиране и премахване (stop)
```bash
docker stop notes-api
docker rm notes-api
```

## Стартиране с Compose

### Стартиране и изграждане (up)
```bash
docker compose up -d --build
```

### Проверка на статус и логове (ps, logs)
```bash
docker compose ps
docker compose logs -f app
```

### Спиране и разлика между `down` и `down -v`
- `docker compose down` — спира и изтрива контейнерите и мрежата, но **запазва** именуваните volumes (данните в базата остават).
- `docker compose down -v` — спира и изтрива контейнерите, мрежата **и всички volumes** (данните в базата се изтриват безвъзвратно).
