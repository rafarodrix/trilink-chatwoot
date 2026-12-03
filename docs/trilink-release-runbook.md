# Trilink — qualification and release runbook (CW01–CW08)

## Candidate and scope

Baseline 027e59e32e70c861aa4cca62bb8319c0b0ed20fe (develop), after upstream synchronization 4bfcdf84843947fe8e467acf3912ed83c1815d80. package.json declares 4.20.3; this is a fork snapshot including post-tag changes, not an exact upstream stable tag. The later commit enables Help Center and widget portal integration. Do not follow develop automatically in production. Build an explicit reviewed commit; approve the resulting image digest in staging before changing Dokploy. Do not claim tests passed without evidence.

## Customization audit

- Public portal controller has native slug/archived lookup, locale, layout and indexing controls; widget JSON and HTML use inbox.portal.widget_data. Test public/published articles, draft preview, archived portals, account boundaries and widget with/without a linked portal. Public content only; keep Syspro internal documentation in Portal.
- Widget HTML explicitly sets disableBranding true; JSON uses account feature flag. Review consistency and edition/license before changing. Preserve existing appearance until tested.
- Full upstream delta/customizations audit still required: compare against upstream v4.20.3, classify changes (branding, assets, storage, auth, Help Center, deploy); inspect conflicts in merge commit. Remove only confirmed redundant patches. No new app dependencies.
- Ruby 3.4.13, Node 24.22.1 and pnpm 10.2.0 are already declared in Dockerfile; libvips installed. Verify actual image/GIF loader and assets in build. Sidekiq config includes async_database_migration; queue presence is not consumption evidence.

## Release contract

Workflow Trilink Chatwoot release image builds outside VPS, runs basic image checks and publishes only on manual dispatch. GitHub Actions access, registry permissions and runner availability must be confirmed. PR build does not publish. No deploy is triggered. Record Git SHA, digest, CI evidence, image scan and approval. Dokploy uses docker-compose.production.yaml with CHATWOOT_IMAGE_NAME=ghcr.io/rafarodrix/trilink-chatwoot@sha256:<approved-digest>. Configure registry read credentials in Dokploy if private. All three services use same image. Existing DB/Redis/storage, env, encryption and signing secrets, networks and domain unchanged. Logs rotate. Port 3000 mapping intentionally preserved until Traefik path and consumers are verified; then remove public mapping in separate approved change. Do not change concurrency without measuring CPU, memory and DB pools. No auto-deploy from develop. Production branch/ref can be selected after staging approval; pin exact commit and digest.

## Staging and recovery gate

Use isolated PostgreSQL with required extensions, isolated Redis and storage/bucket prefix, different hostname and secrets, no real outbound WhatsApp/email/webhook destinations, restricted access. Prefer sanitized data; never expose production dump or customer data. No parallel permanent staging on constrained production VPS. Build on external runner. Verify backups of PostgreSQL (custom dump, checksum, independent encrypted copy, restore rehearsal), local attachments or object storage plus metadata and configuration, current image digest, DB/Redis versions and free disk for indexes. Keep migration logs private. Record schema migration status before and after, validate extension compatibility and restored data. Review actual migration list and lock/IO impact before approval.

In staging run db:chatwoot_prepare using candidate image, wait for successful exit, then start Rails/Sidekiq. Existing Compose migration dependency ensures new services wait; it does not stop old services or freeze writes. For production use maintenance window, stop old Rails and Sidekiq/ingress writes safely, take final consistent backup, run migration once, start candidate and verify. Never run db:reset, down -v or prune volumes. Rollback image alone is not guaranteed after schema changes; rehearse recovery into isolated DB, reconcile writes and restore compatible app/database/storage together if needed. Do not activate last_message_sort until backfill for each intended account completes and ordering is validated; job accepts Account object, batches 100, uses async_database_migration. Monitor queue age, failures and retries.

## Portal / Evolution compatibility matrix

Portal repository documentacao-syspro main: ChatwootClient observed string message_type incoming/outgoing (including private notes); no numeric coercion needed for inspected paths. Controller checks x-chatwoot-signature and x-chatwoot-timestamp, raw body, freshness and HMAC SHA256 timestamp + dot + body with constant-time compare. Sender implementation and actual wire compatibility still require validation. Test valid/invalid/missing/stale signatures, duplicate delivery, wrong account/inbox, no outbound from private notes or activity, contact updates, conversation resolution/reopen, quoted replies/delete, text/image/audio/sticker/attachments in both directions, SSO, Dashboard App context, ticket and RMM permissions. Verify real delivery, not just HTTP 200. Preserve webhook secrets and reject unsigned requests; do not disable auth to make staging pass. Verify Meta secrets only for channels actually used. No test against live customers.

## Release checklist

- CW01 partial: inspected Help Center/widget/branding; full upstream diff pending.
- CW02 partial: snapshot and runtime declarations confirmed; RSpec/Vitest/build pending.
- CW03 implemented release policy; production ref promotion pending.
- CW04 implemented image-only Compose and log rotation; config/runtime validation pending.
- CW05 workflow authored; runner execution/publish/digest and security scan pending.
- CW06 runbook defined; backup/restore and migrations not executed.
- CW07 static client review; end-to-end regression pending.
- CW08 static receiver review; sender signing, channel secrets, exposure and regression pending.

Approve production only after all gates have evidence; monitor 5xx, WebSocket, queue age, database connections, disk, memory and real delivery. No production deployment or migration authorized by this runbook.

## Fine tuning after production upgrade

Operator reports successful production deploy and Chatwoot working; deployed SHA, image digest, backup restore and full regression evidence are not independently verified. Do not redeploy solely to apply these candidate changes. Shared Compose environment eliminates three repeated blocks; FRONTEND_URL, SECRET_KEY_BASE, DATABASE_URL and REDIS_URL must be nonempty. Existing storage settings and port mapping preserved. Stop grace period is 60s; this is not a guarantee all jobs drain. CI exercises required configuration with synthetic values only. Measure Rails/Sidekiq memory, CPU, queue latency and DB connections before changing concurrency; record baseline during normal and peak workload. No production limits changed.
