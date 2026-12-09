# Десктоп-клиент

Клиент ленты картинок (Tkinter). Работает через API Gateway.

## Запуск

Нужны Docker с Compose и Python 3 с Tkinter.

1. Поднять систему (из корня репозитория):
   ```bash
   docker compose up -d --build
   ```
2. Запустить клиент:
   ```bash
   pip install -r services/desktop/requirements.txt
   python services/desktop/app.py
   ```

По умолчанию клиент подключается к `http://localhost:8000`. Другой адрес задаётся переменной `API_URL`:

```bash
API_URL=http://<адрес>:8000 python services/desktop/app.py
```
