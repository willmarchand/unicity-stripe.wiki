Welcome to the unicity-stripe wiki!
`some code here`

```php
if (substr($_POST['stripeEventType'], 0, 15) == 'payment_intent.') {
	$stripeResult = stripe_payment_intent_callback();
	$stripePaymentIntent = $stripeResult['data']['paymentIntent'];
	$paymentRef = $stripePaymentIntent->id;
}
if ($stripeResult['result'] == true) { 
	// post-payment processing
} else {
	// error handling
}
echo 'Callback status: SUCCESS';
```