* `PAYMENTS_HOST` (like `http://example.com`)
* `IPN_HOST` (like `http://example.com`)
* `FROM_EMAIL` the email from which emails are sent
* `PROLONG_PAYMENT_VIEW` the name of the view to which email reminders direct the customer, see the main page
* `PAYMENTS_DAYS_BEFORE_DUE_REMIND` send payment reminders (for manual recurring payments) this number of days before due date
* `PAYMENTS_DAYS_BEFORE_TRIAL_END_REMIND` send remind email to subscribe this number of days before the trial period ends
* `USE_TZ` needs further investigation
* `PAYPAL_EMAIL` PayPal account email; `PAYPAL_ID` PayPal account ID; `PAYPAL_CLIENT_ID` and `PAYPAL_SECRET` PayPal client_id and secret
* `PAYPAL_DEBUG` PayPal works in debug mode (not real payments)
* `PAYMENTS_REALM` a short word (without spaces) to denote the application: Example: `"labor"`

PayPal client_id and secret are obtained at
https://developer.paypal.com/developer/applications/