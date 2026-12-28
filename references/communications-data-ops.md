# Communications, CRM, and Data Operations

Load this reference for outbound email/SMS/chat, CRM and spreadsheet updates, database persistence, lead enrichment, scraping, and research automation.

### 6. Email, messaging, and outbound communication checks

For workflows that send emails, SMS, chat messages, or social posts:
- Verify recipient and sender mappings, subject/body construction, message format, and thread/reply behaviour.
- Confirm that the exact message body and subject are produced by upstream nodes in the format expected by the send node.
- Check opt-out, unsubscribe, suppression-list, consent, and contact-preference handling where applicable.
- Prevent duplicate sends using a stable message/event key or equivalent idempotency strategy.
- Handle auto-replies, bounces, forwarded messages, empty bodies, attachments, multiple replies, and malformed sender metadata.
- Check whether an AI-generated response is grounded in the correct knowledge base, product, geography, currency, policy version, and date.
- Add human approval for sensitive, high-impact, unusual, or externally consequential communications when appropriate.
- Verify send failure handling and avoid blind retries that can send duplicates.

### 7. CRM, spreadsheet, and database integrity checks

For every persistence node:
- Verify document/base/table/sheet selection and field mappings are visible and configured, or mark them unverified.
- Check required columns, field types, date/number formats, null handling, and source-to-destination mapping.
- Check append versus update/upsert behaviour and whether a stable unique key exists.
- Check duplicate handling across repeated triggers, retries, and concurrent executions.
- Check partial writes, failed updates, pagination/row limits, and recovery/reconciliation.
- Ensure personal or sensitive data is not copied into unnecessary columns, logs, or downstream systems.

### 8. Lead enrichment, scraping, and research checks

For workflows that collect business or personal information:
- Identify the source, collection scope, freshness, and reliability of each field.
- Distinguish measured data from inferred data and model-generated commentary.
- Do not let the AI make factual claims that the collected data does not support.
- Check URL normalization, duplicate entities, missing websites, invalid records, stale results, and source attribution.
- Collect only fields needed for the stated purpose; review personal-data collection settings and downstream sharing.
- Verify API limits, pagination, partial results, and scraper/provider failure behaviour.

