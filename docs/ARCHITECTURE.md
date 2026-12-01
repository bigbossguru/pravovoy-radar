# Architecture v0.1

## Рекомендуемый подход
Модульный монолит на Python. Не вводить микросервисы на MVP.

## Поток
Source registry -> scheduler/fetchers -> raw document storage -> normalization -> deduplication -> event extraction -> classification/status -> risk assessment -> review queue -> Telegram publisher.

## Компоненты
- `registry`: чтение и валидация списка источников.
- `fetchers`: HTTP/RSS/HTML/PDF сборщики с отдельным адаптером на источник.
- `storage`: SQLite 3 (файл `data/radar.db`, режим WAL) и файловое хранилище оригиналов.
- `normalization`: извлечение текста и нормализация метаданных.
- `deduplication`: URL canonicalization + content hash + similarity.
- `analysis`: LLM через интерфейс провайдера; JSON schema output.
- `review`: очередь проверки человеком.
- `telegram`: публичный канал и персональный бот.
- `observability`: логи, метрики, heartbeat источников и оповещения об ошибках.

## Бюджетные решения
- SQLite 3 вместо отдельного сервера БД: один процесс, ноль администрирования. Поиск — FTS5.
- Redis/Celery не обязательны в самом первом прототипе: APScheduler/asyncio достаточно. Добавить очередь при росте.
- Сначала локальное файловое хранилище; интерфейс хранения должен позволять перейти на S3.
- LLM вызывать только для новых/изменённых документов после фильтрации и дедупликации.

## Надёжность
- У каждого источника свой адаптер и тест.
- Использовать ETag/Last-Modified, если сервер их отдаёт.
- Экспоненциальный backoff, лимиты запросов и случайный jitter.
- Не обходить CAPTCHA, логины и ограничения доступа.
- Не удалять старые версии документов.
