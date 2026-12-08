# Лента картинок (apotheosis)

Учебный прототип распределённой платформы с бесконечной персональной лентой
картинок: шардированная Feed DB, рекомендации по тегам, события через брокер с
дедупликацией. Подробности — в `docs/tr.md` и `docs/api.md`.

## Запуск

```bash
docker compose up -d --build            # весь стенд
pip install -r services/desktop/requirements.txt
python services/desktop/app.py          # клиент, ходит в http://localhost:8000
```

Без Keycloak (любой токен `stub:<логин>`): `AUTH_MODE=stub docker compose up -d --build`.

| Сервис | Порт | Что делает |
|---|---|---|
| api-gateway | 8000 | вход клиента, авторизация (Keycloak), валидация |
| feed | 8001 | лента, пины, лайки и просмотры, outbox → брокер |
| recommender | 8002 | ранжирование, холодный старт, потребитель событий |
| keycloak | 8080 | сервис входа (`admin` / `admin`) |
| minio | 9000, 9001 | файлы пинов (`minioadmin` / `minioadmin`) |
| n1a..n3b | — | Feed DB: 3 узла хеш-кольца, у каждого мастер и синхронная реплика (Patroni) |
| etcd1..3 | — | лидеры кластеров Patroni и состав кольца Feed |
| recommender-db | 5440 | Recommender DB |
| redis | 6379 | кэш порций ленты и брокер (Redis Stream `events`) |

Стенд на двух ноутбуках (опционально для кластерного демо): `services/deploy/cluster/README.md`.
План тестирования (E2E и интеграционные): `docs/testplan.md`; каскадные отказы: `docs/cascading-failures.md`.

По умолчанию псевдоюзеры отключены (`SEED_DEMO=0`). При `SEED_DEMO=1` Feed при первом старте загружает 24 демо-пина и лайки демо-пользователей.

## Команды для демонстрации

```bash
# Лидер и реплика шарда (аналогично n2a, n3a)
docker compose exec n1a patronictl -c /etc/patroni.yml list
# Состав кольца, мастера и состояние circuit breaker
curl -s http://localhost:8001/health | python3 -m json.tool
# На каком шарде и мастере лежат данные пользователя (seva->N1, polina->N2->N4, sasha->N3)
docker compose exec feed python -m server.demo_tools where seva
# Сходимость Feed DB и Recommender DB; повторная доставка 5 событий; счётчики consumer
docker compose exec feed python -m server.demo_tools consistency
docker compose exec feed python -m server.demo_tools replay 5
curl -s http://localhost:8002/internal/consumer
# Аварийный failover мастера (T11) и зависание Recommender (T10)
docker compose kill n1a                    # затем: docker compose start n1a
docker compose pause recommender           # затем: docker compose unpause recommender
# Онлайн-добавление и удаление узла N4 (T13)
docker compose --profile n4 up -d n4a n4b
docker compose exec feed python -m server.migrate add N4
docker compose exec feed python -m server.migrate status
docker compose exec feed python -m server.migrate remove N4
```

## Структура
- `services/` — код сервисов: `api-gateway`, `feed` (HTTP-сервис в `feed/server/`),
  `recommender`, `desktop`; `deploy/` — только узлы БД и Redis для тестов Feed
- `docs/` — ТР (техрешение), архитектура, API
- `.github/` — шаблоны задач и PR

## Как работать
1. Создайте ветку от `main`.
2. Пишите код в `services/<service>/`.
3. Если меняете архитектуру — обновляйте `docs/tr.md`.
4. Делайте PR в `main` — используйте шаблон PR.

## Требования к PR (минимум)
- Понятное описание
- Обновлённые docs при архитектурных изменениях
- Запускается локально (опишите в `services/<service>/README.md`)
