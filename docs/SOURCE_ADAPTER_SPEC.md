# Source adapter specification

Каждый адаптер должен реализовать:
- `fetch(source_config) -> list[RawItem]`
- `normalize(raw_item) -> NormalizedDocument`
- `healthcheck() -> SourceHealth`

NormalizedDocument:
- source_id
- canonical_url
- title
- published_at (nullable)
- discovered_at
- mime_type
- raw_bytes or raw_storage_uri
- extracted_text (nullable)
- content_hash
- version_identifier (nullable)
- metadata_json

## Поведение
1. Соблюдать условия использования, robots.txt и разумные лимиты запросов.
2. Предпочитать API/RSS; HTML polling — только если разрешён и устойчив.
3. Использовать ETag/Last-Modified при наличии.
4. Не считать дату скачивания датой публикации.
5. Сохранять сырой документ до обработки.
6. Повторно обрабатывать только при изменении content_hash или версии.
7. Ошибки источника логировать с кодом и временем; не удалять источник автоматически.
8. Не пытаться обходить CAPTCHA, авторизацию, paywall и блокировки.

## Первая реализация
Начать с `pravo.gov.ru`, `sozd.duma.gov.ru`, `regulation.gov.ru`, `cbr.ru` и `uralsib.ru`.
Сначала провести техническую разведку: проверить доступные публичные страницы, форматы документов, стабильные идентификаторы, условия автоматического доступа. Не предполагать наличие публичного API или RSS, пока это не подтверждено.
