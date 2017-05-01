`BaseTransaction` model (an object representing a redirect from your server to the payment processor's server) with subclasses `SimpleTransaction` and `SubscriptionTransaction` has the following fields:

* **processor** the payment processor.
* **creation_date** an `auto_now_add` field
* **item** the item (something sold) of this transaction (`SimpleItem` or `SubscriptiobnItem` for `SimpleTransaction` and `SubscriptionTransaction`)

`Item` model (something sold) has the following fields:

* **creation_date** an `auto_now_add` field
* **product** product reference
* **product_qty** the quantity of the product (default `1`)
* **blocked** if the account is blocked for some misbehavior
* **currency** (usually `'USD'`) the payment currency. This field is ignored for manual mode recurring transactions
* **price** and **shipping** price and shipping price for the transaction. For recurring transactions it means price per recurring period
* **gratis** True if the service is offered for free
* **reminders_sent** keeps which reminder emails were sent and which were not yet
* **old_subscription** that subscription is automatically canceled when we receive a [notification](IPN) that our item is sold. This is useful for upgrading from one price plan to another one

`SimpleItem` model (an item which is paid once, not a subscription) has the following fields:

* **paid** True if the product is paid (only for non-recurring transactions)

`SubscriptionItem` model (an item which is paid as a subscription, for example each month) has the following fields:

* `active_subscription` the payment processor's subscription active for this item. If `active_subscription is None` then the item is in manual subscription mode, that is it can be paid with manual payments
* **due_payment_date** the date the next payment is requested for
* **payment_deadline** the very last payment date. The service may be disabled or terminated if past this date
* **last_payment** the data when the last (recurring) payment happened
* **trial** if we are in trial period (`False` for additional trial period added for 29, 30, 31 dates)

* **grace_period** additional time period not to suspend the service after due payment date
* **payment_period** How often to pay for automatic recurring transactions
* **trial_period** Don't request a payment for the product during this period after the order
* **subinvoice** used internally to prevent more than one payment for the same transaction

`ProlongItem` model (manual prolongation of a manual mode subscription payment) has the following fields:

* **parent** the subscription item which we want to prolong
* **prolong** the time period (for example, "3 months") which we want to add to the `parent` item due payment date

`Subscription` model (characterizing a subscription, either in automatic recurring mode or with multiple manual payments) has the following fields:

* **transaction** the transaction (a redirect to a payment processor)
* **subscription_reference** the ID of a subscription in the payment processor