# Architecture

Components: CRM contact and opportunity records, invoice or checkout step, payment provider, webhook listener or native integration, reminder workflow, failed payment recovery workflow, owner task queue, and a payment status dashboard. Key fields: invoice number, amount, currency, due date, payment status, payment link, transaction reference, reminder count, and last reminder date. Message timing is driven by due date and payment status, not by fixed calendar dates, so the same workflow works for invoices issued on any day.

## Design notes

Keep the design simple enough for the business owner to understand at a glance. Every automated step should be visible in the CRM or system log, every manual decision should have a clear owner, and every message or configuration change should be traceable back to a recorded trigger.
