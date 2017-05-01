For email reminders to work, call `Transaction.send_reminders()` at least every day (use Cron). FIXME: Make a method with generic name (not specific to email reminders).

Email reminders for recurring payments are sent (if it is yet not paid):

1. 15 days before due payment (or as configured below)

1. at due payment date

1. day before deadline

Email reminders are not sent at all if we are in automatic recurring mode.

We days before due payment accordingly

```
#!python
PAYMENTS_DAYS_BEFORE_DUE_REMIND = 15
```