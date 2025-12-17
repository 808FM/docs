# AzuraCast API

Документация по API для автоматизации 808FM.

## Общая информация

- **Base URL:** `http://localhost:8888/api`
- **Swagger UI:** `http://localhost:8888/api/`
- **Аутентификация:** Header `X-API-Key: your_key`
- **Всего endpoints:** 250+

## Ключевые endpoints

### Now Playing & Мониторинг

```
GET /nowplaying                          # Все станции
GET /nowplaying/{station_id}             # Конкретная станция
GET /station/{station_id}/listeners      # Слушатели
GET /station/{station_id}/history        # История треков
```

### Медиа

```
GET  /station/{id}/files                 # Список файлов
POST /station/{id}/files                 # Загрузить файл
DELETE /station/{id}/file/{id}           # Удалить файл
PUT  /station/{id}/files/batch           # Массовые операции
```

### Плейлисты

```
GET  /station/{id}/playlists             # Список плейлистов
POST /station/{id}/playlists             # Создать
PUT  /station/{id}/playlist/{id}         # Изменить
PUT  /station/{id}/playlist/{id}/toggle  # Вкл/выкл
PUT  /station/{id}/playlist/{id}/order   # Порядок треков
```

### Стримеры/DJ

```
GET  /station/{id}/streamers             # Список DJ
POST /station/{id}/streamers             # Создать DJ
PUT  /station/{id}/streamer/{id}         # Изменить (расписание)
GET  /station/{id}/streamers/broadcasts  # Записи лайвов
GET  /station/{id}/streamer/{id}/broadcast/{id}/download  # Скачать
```

### Очередь

```
GET    /station/{id}/queue               # Текущая очередь
DELETE /station/{id}/queue/{id}          # Удалить из очереди
```

### Webhooks

```
GET  /station/{id}/webhooks              # Список
POST /station/{id}/webhooks              # Создать
PUT  /station/{id}/webhook/{id}/test     # Тестировать
```

### Управление

```
POST /station/{id}/restart               # Перезапуск
POST /station/{id}/backend/{action}      # Управление AutoDJ
POST /station/{id}/frontend/{action}     # Управление стримингом
```

## Примеры использования

### Python: Получить текущий трек

```python
import requests

API_URL = "http://localhost:8888/api"
API_KEY = "your_api_key"

headers = {"X-API-Key": API_KEY}

response = requests.get(f"{API_URL}/nowplaying/1", headers=headers)
data = response.json()

print(f"Сейчас играет: {data['now_playing']['song']['title']}")
print(f"Слушателей: {data['listeners']['current']}")
```

### Python: Обновить расписание DJ

```python
import requests

API_URL = "http://localhost:8888/api"
API_KEY = "your_api_key"
STATION_ID = 1
STREAMER_ID = 1

headers = {"X-API-Key": API_KEY}

schedule = {
    "schedule_items": [
        {
            "start_time": "2000",  # 20:00
            "end_time": "2200",    # 22:00
            "days": [7]            # Воскресенье
        }
    ]
}

response = requests.put(
    f"{API_URL}/station/{STATION_ID}/streamer/{STREAMER_ID}",
    headers=headers,
    json=schedule
)

print(response.json())
```

## Полезные ссылки

- [Официальная документация API](https://www.azuracast.com/docs/developers/apis/)
- [OpenAPI Spec](https://demo.azuracast.com/static/openapi.yml)
