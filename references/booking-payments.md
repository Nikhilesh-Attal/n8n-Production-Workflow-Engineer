# Booking, Reservations, and Payments

Load this reference for appointments, reservations, inventory/slot allocation, orders, payment collection, refunds, cancellations, or rescheduling.

### 3. Booking and reservation workflow classification

Do not call a workflow a confirmed booking system merely because it collects booking details or writes a booking request to a spreadsheet.

Classify it accurately as one or more of:
- **Request intake**: collects and records a request.
- **Availability check**: checks whether a requested slot/resource is available.
- **Provisional hold**: temporarily reserves a slot/resource.
- **Confirmed booking**: successfully commits a reservation in the authoritative booking/calendar system and communicates confirmation.
- **Booking management**: supports cancellation, rescheduling, status changes, and reconciliation.

For workflows involving bookings, verify:
- Whether availability is checked against the authoritative source.
- Whether the selected slot is rechecked or locked before final commit to prevent race conditions.
- Whether a successful spreadsheet append is incorrectly presented as a confirmed reservation.
- Whether the customer receives an accurate status: received, pending, unavailable, confirmed, failed, or cancelled.
- Whether no-availability, invalid date, missing details, payment failure, calendar failure, and duplicate request paths are handled.
- Whether a booking ID and idempotency strategy exist.
- Whether date/time parsing and user-facing times use the intended timezone.
- Whether attachment uploads preserve the original booking fields and produce a stable file reference.
- Whether retries can create duplicate calendar events, messages, or records.

A workflow that only records a request must be described as request intake, not as a complete booking automation.

## Payment and order safeguards

- Separate payment intent creation, payment authorization, capture, refund, and settlement states. Do not collapse them into a single “paid” flag.
- Verify payment status against the authoritative provider response or webhook, not a browser redirect or user-supplied claim. Validate webhook signatures and replay protection using provider guidance.
- Use provider-supported idempotency keys for payment/order creation and refunds. Store the key and provider transaction ID for reconciliation.
- Do not blindly retry a timed-out charge, capture, refund, or order creation. First query the provider for the original operation's status.
- Handle asynchronous payment states, delayed webhooks, duplicate/out-of-order events, partial refunds, disputes, and reconciliation mismatches.
- Never log full card data, security codes, payment secrets, or unnecessary personal information. Use provider-hosted/tokenized payment flows where appropriate.
- Keep inventory/booking commitment consistent with payment state. Define what happens when payment succeeds but reservation commit fails, and when a reservation is held but payment expires.
- Make customer-facing messages match the authoritative state. “Request received,” “payment pending,” “authorized,” “captured,” and “confirmed” are not interchangeable.

