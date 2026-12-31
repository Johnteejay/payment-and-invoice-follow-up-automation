# Payment Follow Up Flow

1. An invoice, proposal, or checkout link is created and linked to the correct contact and opportunity in the CRM.
2. The system sends the payment link with the amount, due date, and what happens after payment, using placeholders such as {{invoice.amount}} and {{payment_link}}.
3. Payment status is watched through the payment provider webhook or CRM integration, covering paid, pending, failed, and refunded states.
4. Unpaid invoices enter a reminder path with sensible spacing, for example a friendly note before the due date, one on the due date, and a firmer note after it.
5. A failed payment triggers a separate recovery path with an update card link, a clear reason in plain language, and a pause on delivery steps that depend on payment.
6. Every reminder checks the current status first, so a client who has just paid never receives a chasing message.
7. Successful payment stops all reminders, logs the transaction reference, moves the opportunity stage, and starts onboarding or fulfilment.
8. Invoices that stay unpaid after the final reminder create an owner task with the full history, so the decision to pause, extend, or cancel is made by a person.

## Stop conditions

Stop and hand over to a person when the recorded status is unclear, when a client replies asking for help, or when a check fails twice in a row. Automation should make the next human step obvious, never hide a problem.
