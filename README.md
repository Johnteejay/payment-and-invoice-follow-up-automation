# Payment and Invoice Follow Up Automation

A connected system design for sending payment links, following up on unpaid invoices, recovering failed payments, and keeping the CRM accurate without manual chasing.

## Overview

Many coaches, consultants, and service businesses lose time and cash flow between sending an invoice and actually getting paid. This design connects the invoice or checkout step to the CRM so every payment state is visible. When an invoice is issued, the client receives a clear payment link and a receipt expectation. If payment does not arrive, a short reminder sequence runs with polite spacing. If a card payment fails, the client gets a simple update payment path and the owner gets a task only when a human touch is needed. Once payment succeeds, reminders stop at once, the contact record is updated, and the next step in onboarding or delivery is triggered.

## Structure

- `README.md` explains the system, the workflow, and the implementation notes.
- `docs/architecture.md` maps the components, data fields, and design decisions.
- `docs/security.md` covers access, data handling, and safe configuration.
- `workflows/payment-follow-up-flow.md` gives the step by step logic, including checks and stop conditions.

## Workflow

1. An invoice, proposal, or checkout link is created and linked to the correct contact and opportunity in the CRM.
2. The system sends the payment link with the amount, due date, and what happens after payment, using placeholders such as {{invoice.amount}} and {{payment_link}}.
3. Payment status is watched through the payment provider webhook or CRM integration, covering paid, pending, failed, and refunded states.
4. Unpaid invoices enter a reminder path with sensible spacing, for example a friendly note before the due date, one on the due date, and a firmer note after it.
5. A failed payment triggers a separate recovery path with an update card link, a clear reason in plain language, and a pause on delivery steps that depend on payment.
6. Every reminder checks the current status first, so a client who has just paid never receives a chasing message.
7. Successful payment stops all reminders, logs the transaction reference, moves the opportunity stage, and starts onboarding or fulfilment.
8. Invoices that stay unpaid after the final reminder create an owner task with the full history, so the decision to pause, extend, or cancel is made by a person.

## Implementation notes

- Build this in a CRM with workflow automation such as GoHighLevel or HubSpot, connected to a payment provider such as Stripe or a similar platform through its official integration or webhooks.
- Keep one source of truth for payment status. The CRM should read status from the payment provider, not from manually edited fields.
- Write reminder copy in a calm, helpful tone. State the amount, the due date, and one clear payment action in every message.
- Add an internal dashboard view: invoices issued, paid on time, overdue, failed payments waiting, and revenue recovered after reminders.
- Test with internal contacts and test mode payments first, covering paid, failed, refunded, and paid after reminder cases before going live.
- Review reminder timing monthly. If most clients pay after the first reminder, later reminders can be softened or removed.

## Security considerations

- Never store full card numbers in the CRM, in workflow text, or in documents. Card details belong only with the payment provider.
- Keep payment provider API keys and webhook secrets in the platform credential store, never inside message templates or shared files.
- Use placeholder values such as {{contact.first_name}}, {{invoice.number}}, and {{payment_link}} in templates. Never hard code real client details.
- Limit who can view invoice and payment records with role based access, and review that access when team members change.
- Verify webhook signatures where the platform supports it, so payment status changes only come from the real provider.
- Set a retention rule for old invoice records and delete or archive records in line with the business accounting policy.

## About John Adetoye

John Adetoye works in Marketing & CRM Automation | Business Growth Systems, helping coaches, consultants, and business owners turn attention into clients through connected follow up systems, CRM automation, and clear client journeys.

Portfolio: https://www.behance.net/arieldigital2024
