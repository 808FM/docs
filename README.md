# 808FM Documentation

Центральная документация проекта 808FM.

## Проекты

| Репозиторий | Описание | Статус |
|-------------|----------|--------|
| [AzuraCast](../AzuraCast/) | Интернет-радиостанция | ✅ Работает |
| bot | Telegram-бот для DJ | 📋 Планируется |

## Быстрые ссылки

- [Архитектура проекта](./architecture.md)
- [AzuraCast API](./azuracast-api.md)
- [Гайд для диджеев](./dj-guide.md)
- [Идеи и планы](./ideas.md)

## Стек

- **Радиостанция:** AzuraCast (Docker)
- **Стриминг:** Icecast / Liquidsoap
- **DJ-софт:** Traktor Pro, BUTT

## Локальный доступ

| Сервис | URL |
|--------|-----|
| AzuraCast Admin | http://localhost:8888 |
| API Swagger | http://localhost:8888/api/ |
| Радио поток | http://localhost:8000/radio.mp3 |
