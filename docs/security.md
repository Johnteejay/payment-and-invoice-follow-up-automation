# Security

Consent and contact rules still apply to payment reminders where local law requires them, and opt outs must be honoured for marketing messages even when payment messages continue. Access to payment records should be limited to the owner and trusted finance roles. Webhook endpoints should verify signatures, and failed verification attempts should be logged. No card data, bank details, or provider secrets should ever appear in CRM notes, workflow steps, or exported files. Example values in this repository are placeholders only.

## Handling rules

Use placeholder values in all shared documents. Keep credentials in the platform credential store. Review access regularly, honour opt outs where they apply, and delete records that are no longer needed in line with the business retention policy.
