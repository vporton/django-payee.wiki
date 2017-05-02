Subscription payments are created [like regular payments](Introduction) but with `SubscriptionItem` instead of `SimpleItem` and `SubscriptionTransaction` instead of `SimpleTransaction`:

    item = SubscriptionItem(product=product,
                            currency='EUR',
                            price=14.35,
                            trial=True,
                            payment_period_unit=Period.UNIT_MONTHS,
                            payment_period_count=1,
                            trial_period_unit=Period.UNIT_MONTHS,
                            trial_period_count=2)
    item.set_payment_date(datetime.date.today() + datetime.timedelta(days=30))
    item.start_trial()  # call only if trial_period_count != 0

    transaction = SubscriptionTransaction.objects.create(processor=processor, item=item)
    return form.make_purchase_from_form(hash, transaction)

After creation of item call `item.set_payment_date()`. If the trial period is non-zero, call also `item.start_trial()`.