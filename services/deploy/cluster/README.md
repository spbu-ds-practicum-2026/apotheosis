# Стенд на двух ноутбуках

| | Ноутбук 1 (`pc1.yml`) | Ноутбук 2 (`pc2.yml`) |
|---|---|---|
| etcd | etcd1, etcd2 | etcd3 |
| Feed DB (Patroni) | n1a, n2b, n3a (+ n4b) | n1b, n2a, n3b (+ n4a) |
| Сервисы | Feed, API Gateway, Recommender + его БД, Redis, хранилище | Feed, API Gateway |

Каждый узел кольца N1–N3 — кластер Patroni из двух участников на разных ноутбуках: мастер
и синхронная реплика. Кто мастер, решает Patroni.

## Запуск

1. На обоих ноутбуках: репозиторий на ветке, в `cluster.env` IP обоих ноутбуков (`hostname -I`).
2. Порты (если включён ufw):
   - ноутбук 1: `sudo ufw allow 2379,2380,2381,2382,5441:5444,8041:8044,8000,8001,8002,9000,6379/tcp`
   - ноутбук 2: `sudo ufw allow 2379,2380,5441:5444,8041:8044,8000,8001/tcp`
3. Запуск (в любом порядке, etcd и Patroni дождутся друг друга):
   ```bash
   cd services/deploy/cluster
   docker compose -f pc2.yml --env-file cluster.env up -d --build   # ноутбук 2
   docker compose -f pc1.yml --env-file cluster.env up -d --build   # ноутбук 1
   ```
4. Проверка:
   ```bash
   DC="docker compose -f pc1.yml --env-file cluster.env"   # на ноутбуке 2 — pc2.yml
   $DC exec n1a patronictl -c /etc/patroni.yml list        # кластер feed-n1: Leader и Sync Standby
   curl -s http://localhost:8001/health | python3 -m json.tool   # topology: кольцо и мастера
   $DC logs feed | grep "демо-данные"
   ```
5. Клиент на каждом ноутбуке — к своему Gateway: `API_URL=http://<IP этого ноутбука>:8000 python services/desktop/app.py`.

Первый запуск собирает образ Patroni (PostgreSQL 16 + Patroni), это несколько минут.
