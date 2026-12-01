# Data model v0.1

## source
`id`, `name`, `url`, `category`, `source_type`, `trust_level`, `fetch_method`, `poll_interval`, `enabled`, `last_success_at`, `last_error_at`, `created_at`, `updated_at`

## document
`id`, `source_id`, `canonical_url`, `title`, `published_at`, `discovered_at`, `document_type`, `mime_type`, `language`, `content_hash`, `raw_storage_uri`, `extracted_text`, `http_etag`, `http_last_modified`, `fetch_status`

## document_version
`id`, `document_id`, `version_hash`, `raw_storage_uri`, `extracted_text`, `observed_at`, `change_summary`

## event
`id`, `title`, `summary`, `category`, `jurisdiction`, `status`, `risk_score`, `confidence_score`, `effective_from`, `announced_at`, `first_seen_at`, `last_verified_at`, `review_status`

## event_source
`event_id`, `document_id`, `evidence_excerpt`, `supports_claim`

## assessment
`id`, `event_id`, `model_name`, `prompt_version`, `risk_breakdown_json`, `confidence_breakdown_json`, `created_at`, `reviewer_id`, `review_result`

## user / subscription / notification
User data minimal: Telegram numeric ID, language, created_at; subscriptions by category and alert level; notification delivery log. Do not collect passport, bank account or other sensitive identifiers.

## Important
Store timestamps in UTC; preserve source timezone where known. Keep `published_at`, `discovered_at` and `effective_from` distinct.
