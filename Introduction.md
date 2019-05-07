This is a short introduction of how to use Debits.

First you create a HTML form like this:

    <form method="post" action="{% url 'do-purchase' %}">
      {% csrf_token %}
      <input type="hidden" name="image_url" value="http://example.com/myimage.gif" />
      <input type="hidden" name="no_note" value="1" />
      <input type="submit" value="Pay with PayPal" />
    </form>

where `do-purchase` is a view which actually initiates the purchase (see below).

Note that the form may contain [PayPal variables](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/Appx_websitestandard_htmlvariables/) such as `image_url` or `no_note`.

Do not include the PayPal variables specific for a product, such as `custom` or `incvoice`, as they will be automatically added by the view.

Add `do-purchase` view to your `urls.py`:

    url(r'^pay$', views.purchase_view, name='do-purchase'),

and create the view (TODO: Outdated here, see the `debits.debits_base.views` for correct new code):

    def purchase_view(request):
        hash = request.POST.dict()
        # You may create or tweak `hash` variable instead of using HTML variables from the form (as described above)
        form = MyPayPalForm(request)
        processor_id = debits.debits_base.processors.PAYMENT_PROCESSOR_PAYPAL
        processor = debits.debits_base.models.PaymentProcessor.objects.get(pk=processor_id)
        product = Product.objects.get(pk=1)  # first create a Product model and store it's PK somewhere
        # SimpleItem class is for non-recurring payments
        item = SimpleItem.objects.create(product=product,
                                         currency='USD',  # optional
                                         price=17.99)
        purchase = SimplePurchase.objects.create(item=item)
        transaction = SimpleTransaction.objects.create(processor=processor, purchase=purchase)
        return form.make_purchase_from_form(hash, transaction)

Don't forget to create `MyPayPalForm` used in the above code:

    class MyPayPalForm(PayPalForm):
        def __init__(self, request):
            self.request = request

        @classmethod
        def ipn_name(cls):
            return 'paypal-ipn'

Also add to `urls.py`

    url(r'^paypal/ipn$', MyPayPalIPN.as_view(), name='paypal-ipn')

Voila, now submitting the form will redirect the user to the payment processor site asking him to purchase your item.

How your server will know that the user made a purchase? See [IPN](IPN).