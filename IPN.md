IPN is how PayPal calls notifications from their server to your server (for example, that a purchase has happened).

To use IPN, create a class like this:

    class MyPayPalIPN(PayPalIPN):
        # called on regular payment
        def on_payment(self, payment):
            pass

        def on_subscription_created(self, POST, subscription):
            pass

        def on_subscription_canceled(self, POST, subscription):
            pass

You can use `on_subscription_created()` and `on_subscription_canceled()` to start/stop (allow/disallow) a paid subscription service to your user. Note that in the current Debits version `on_subscription_created()` may be called when the subscription is already active and likewise `on_subscription_canceled()` may be called when the subscription is already inactive (that is these functions may be called more than once).

Note that you alternatively can check if the customer is subscribed now by `SubscriptionItem.quick_is_active(item_id)` or by (may be a little slower) `item.is_active()`.