# Стенд на двух ноутбуках

| | Ноутбук 1 (`pc1.yml`) | Ноутбук 2 (`pc2.yml`) |
|---|---|---|
| etcd | etcd1, etcd2 | etcd3 |
| Feed DB (Patroni) | n1a, n2b, n3a (+ n4b) | n1b, n2a, n3b (+ n4a) |
| Сервисы | Feed, API Gateway, Recommender + его БД, Redis, хранилище, Keycloak | Feed, API Gateway |

Каждый узел кольца N1–N3 — кластер Patroni из двух участников на разных ноутбуках: мастер
и синхронная реплика. Кто мастер, решает Patroni.

Keycloak запускается на ноутбуке 1. Оба API Gateway используют единый
сервис авторизации, доступный по адресу `http://<PC1_IP>:8080`.

## Запуск

1. На обоих ноутбуках: одинаковая версия репозитория, в `cluster.env` IP обоих ноутбуков (`hostname -I`).
2. Порты (если включён ufw):
   - ноутбук 1: `sudo ufw allow 2379,2380,2381,2382,5441:5444,8041:8044,8000,8001,8002,9000,6379/tcp`
   - ноутбук 2: `sudo ufw allow 2379,2380,5441:5444,8041:8044,8000,8001/tcp`
   - на ноутбуке 1 разрешить доступ к Keycloak с ноутбука 2, подставив его IP: `sudo ufw allow from <PC2_IP> to any port 8080 proto tcp`
3. На обоих ноутбуках перед запуском Docker Compose задать одинаковый пароль администратора Keycloak в терминале Bash:
   ```bash
   read -rsp "Keycloak password: " KC_PASS
   echo
   export KC_PASS
   ```
   Пароль задаётся локально и не сохраняется в репозитории.
   При последующих запусках использовать тот же пароль.
   В новом терминале переменную необходимо задать повторно.

4. Запуск в том же терминале из корня репозитория (в любом порядке, etcd и Patroni дождутся друг друга).
   На каждом ноутбуке выполнить команду для соответствующего файла:
   ```bash
   cd services/deploy/cluster
   docker compose -f pc2.yml --env-file cluster.env up -d --build   # ноутбук 2
   docker compose -f pc1.yml --env-file cluster.env up -d --build   # ноутбук 1
   ```

5. Проверка:
   ```bash
   DC="docker compose -f pc1.yml --env-file cluster.env"   # на ноутбуке 2 — pc2.yml
   $DC exec n1a patronictl -c /etc/patroni.yml list        # на ноутбуке 2 — n1b
   curl -s http://localhost:8001/health | python3 -m json.tool
   curl -s http://localhost:8000/health | python3 -m json.tool
   ```
   Для API Gateway ожидается `"auth_mode": "keycloak"`.

   Проверка доступности Keycloak с обоих ноутбуков (подставить IP ноутбука 1):
   ```bash
   curl -fsS http://<PC1_IP>:8080/realms/apotheosis/.well-known/openid-configuration
   ```
   Дождаться успешного ответа Keycloak перед регистрацией и входом.

6. Клиент на каждом ноутбуке подключается к своему Gateway.
   Из корня репозитория выполнить:
   ```bash
   API_URL=http://127.0.0.1:8000 python services/desktop/app.py
   ```

## Авторизация

При первом запуске Keycloak импортирует настройки из
`infra/keycloak/realm-apotheosis.json`.

Пользователи сохраняются в Docker-томе `kc-store`.

Перед демонстрацией необходимо зарегистрировать пользователей,
предусмотренных тест-планом, и подготовить демонстрационные данные.

Убедиться, что:
- пользователь, зарегистрированный на одном ноутбуке, может войти на другом;
- вход с неверным паролем отклоняется;
- повторная регистрация занятого логина отклоняется.

Стенд предназначен для запуска в доверенной локальной сети.
Для демонстрации использовать отдельные тестовые пароли.

Первый запуск собирает образ Patroni (PostgreSQL 16 + Patroni)
и загружает образ Keycloak, это может занять несколько минут.