# Retail order and service recovery card

Use this card when a store has a late order, a return waiting for a decision or a product question with no answer. Copy one row per customer issue. Use fictional records when testing a new workflow.

## Copyable queue

| Issue | Source record and checked time | What the customer was promised | Current verified state | Owner and next check | Customer update allowed? |
| --- | --- | --- | --- | --- | --- |
| Late fulfillment | ____ | ____ | ____ | ____ | yes / no / needs review |
| Return or refund | ____ | ____ | ____ | ____ | yes / no / needs review |
| Product question | ____ | ____ | ____ | ____ | yes / no / needs review |

Before contacting the customer, confirm the order or service record, the customer's preferred channel and whether the person handling the case may see the necessary details. A draft reply is not a sent reply. A requested refund is not a completed refund until the payment source confirms it.

## Fictional store test

At a made-up shop, an online order is two days past its stated pickup date. The store's order system still says **processing**, while a staff note says the item might be at the counter. The associate records both sources and their times. The associate asks the stock owner to check the actual item before promising pickup. The customer gets an update only after the store knows the next reliable date.

In the same test, a return request is approved by a manager, but the payment system has no refund confirmation. The queue stays **waiting for source confirmation**. The customer should not be told that the refund is complete.

## Three checks before you close a case

1. **Source:** Can another associate open the original order, return or message and see when it was last updated?
2. **Decision:** Is the owner named, and is a manager approval recorded where the store requires one?
3. **Customer reply:** Does the reply state only what is verified, with a next check time if the answer is still pending?

If a case passes to the next shift, record who will check it next and when the customer should hear back. Use the [retail order and service recovery checklist](https://launchautomation.ai/guides/retail-order-service-recovery-checklist) to define separate handoffs for late orders, return decisions and unanswered product questions.

The [RetailOps store command center](https://launchautomation.ai/ai-command-center/retailops) shows a sample service recovery queue beside customer and stock context. Its public Juniper & Co. demo uses fictional records. Store systems, payment confirmation and customer messaging connections must be agreed and tested for each real implementation.
