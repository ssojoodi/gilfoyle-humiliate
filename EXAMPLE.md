# Sample review: retrying a checkout

**Proposal:** Make checkout more reliable by retrying the entire handler twice on timeout. The handler creates a charge, marks the order paid, and returns a receipt. It generates a fresh payment request ID on each invocation.

## The roast

You turned an ambiguous timeout into a payment plan. The customer did not ask for installments on the same purchase.

## Verdict: Ship with changes

Do not enable whole-handler retries until a retry can resume the same purchase attempt without making another charge.

## Blocker: a timeout can become a second charge

The proposal says each invocation gets a fresh payment request ID. If the provider accepts the first charge but its response is lost, the retry submits a second charge under a different ID. The order may show one receipt while the customer sees two charges. This is a failure path inferred from the proposal, not a reproduced incident.

## What I'd ship

Persist one attempt per logical purchase before calling the provider, with a uniqueness constraint that also covers concurrent submissions. Reuse that attempt's key as the provider idempotency key, if the provider guarantees deduplication for the retry window. Record the charge result against that same attempt and make the local order update safe to reapply. If the result remains unknown after the provider's deduplication window, reconcile before sending another charge. Keep the existing synchronous checkout flow; this doesn't need a new queue.

Before rollout, simulate a provider accepting the charge and dropping the response. Retry with two concurrent requests. Verify there is one provider charge, one paid order, and one receipt. Until that passes, leave automatic retries off.
