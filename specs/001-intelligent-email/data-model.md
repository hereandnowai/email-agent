# Data Model (draft)

**Feature**: Intelligent Email Reader & Promotional Sender

## Entities

### Contact
- `contact_id` (uuid)
- `email` (normalized)
- `first_name`
- `last_name`
- `designation`
- `organization`
- `categories` (array)
- `source_csv_id`
- `status` (active/paused/blacklisted)
- `created_at`, `updated_at`

### Template
- `template_id` (uuid)
- `name`
- `body` (text with variables)
- `subject`
- `variables` (list of permitted variables)
- `created_by`, `last_modified_by`
- `version`

### Rule
- `rule_id` (uuid)
- `owner_id`
- `triggers` (subject/body/recipient conditions)
- `conditions` (logical AND/OR conditions)
- `action` (suggest | auto_send)
- `template_id`
- `priority`

### Campaign / Batch
- `campaign_id`
- `name`
- `selected_categories`
- `daily_limit`
- `strategy` (one-per-day | one-per-category-per-day)
- `status` (active/paused/completed)

### SendHistory / EmailLog
- `log_id` (uuid)
- `contact_id`
- `template_id`
- `campaign_id` (nullable)
- `send_timestamp`
- `status` (queued | sent | delivered | bounced | failed)
- `provider_response`
- `retries`
- `message_id`

### AccountSettings
- `account_id`
- `daily_send_limit`
- `category_strategy`
- `dedup_window_days`
- `auth_connectors_metadata`

## Indexing & Constraints
- Index on normalized `email` (unique per account)
- TTL or partitioned tables for `SendHistory` to support retention policies

## Notes
- This is a draft: finalize field types and constraints in Phase 1 with engineering (DB sizing, indexes, partitioning) based on expected scale.
