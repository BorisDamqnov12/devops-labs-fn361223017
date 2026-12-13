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
