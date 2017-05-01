Every recurring service has "last paid date". If the current date becomes after the last paid date, the service is suspended or terminated.

Every service may be in one of the two states:

* recurring mode: when we know that the customer has a recurring subscription;

* manual mode: the customer is emailed a few days before the last paid date, with email asking to pay.

Recurring mode -> manual mode if the subscription is terminated (for example through the user's PayPal account).

Manual mode -> recurring mode if the user subscribes. To act honestly, we should provide the duration remaining to the set last paid date as "trial period" in this case. Because for PayPal if the trial period is measured in days, it cannot be more than 90 days, we should allow manual mode -> recurring mode switch only in 90 days before last paid date.

Every payment (both explicit manual mode payments and automatic recurring mode payments) advanced the last paid date to the amount of days determined by the payment amount.