**Debits** is a Python Django package for accepting payments in Internet (currently PayPal is supported). It has great subscription payments support, as well as support for regular payments.

## Features

Support for the following advanced features:
* support for both regular and recurring transactions
* support for imitating a subscription payment with any number of manual payments for any paid duration placed whenever the customer wants
* automatic disallowing duplicate payments of the same invoice
* support for automatic cancellation of old subscription as soon as a new subscription is placed by the customer
* sending reminder emails, with customizable templates
* trial period without registering at the payment processor (such as PayPal) site and without asking a credit card
* subscription period and trial period can be any numbers of days, weeks, months, years (subject to payment processor limitations)
* very customizable, for example the example application shipped with the project shows the following features
  * several pricing plans
  * easy subscription and unsubscription
  * switching between pricing plans at any time (subject to PayPal limitations)
  * calculation and automatic adjustment of the remaining time to the due payment when upgrading to a more costly plan

## Usage introduction

[Usage introduction](Introduction)

## All possible kinds of transaction

[Kinds of transaction](Kinds_of_transaction)

## Model fields

[Model fields](Model_fields)

## States of services

[States of services](States_of_services)

## Subscription payments

[Subscription payments](Subscription_payments)

## Adjustment to the first days of a month

_This feature was removed in `develop` branch of the software._

in the case of 29, 30, or 31 date monthly payments or 29 Feb yearly payments we add up to 3 days to the trial period to move to the 1st date of the following month, in order not to meddle with such things as 31 Feb and make sure our behavior is the same for all payment processors (as I am not sure that all payment processors do the same thing in this situation).

Use it like `item.adjust_dates()`.

Note that `make_purchase()` and `make_purchase_from_form()` calls `adjust_dates()` for your automatically.

## Instant payment notifications

[IPN](IPN)

## Email reminders

See [Email reminders](Email_reminders)

## Prolonging payment interface

For a manual recurring payment, when the user is prompted to pay he will be directed (for example, by an email link) to `settings.PROLONG_PAYMENT_VIEW` with transaction ID as the argument defined like

```
#!python
PROLONG_PAYMENT_VIEW = 'main:prolong_payment'
url(r'^prolong-payment/([0-9]+)$', views.prolong_payment),
```

It is a responsibility of a particular software project to provide this page. This page usually should list all available payment processors, flexible payment period, and the possibility to switch to recurring payments.

Note that the software displaying this page should check user permission.

## Upgrading plans in the test application

round(*x*) = floor(*x* + 0.5)

When we upgrade a plan, we divide either the due payment period or the free period in the subscription by the coefficient of price change. After this we apply the function round to the number of days.

When downgrading a plan, the difference paid in advance is lost. (Don't forget to say it in your terms and conditions).

## Reference

* [Django settings variables](Settings_variables)

## Testing application

The testing application also serves as a "template" explaining what structure real applications should have.

See also [Testing application](Testing_application).