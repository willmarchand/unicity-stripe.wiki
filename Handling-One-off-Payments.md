To use the Unicity Stripe library functions, we first need to include the `/lib/stripe.php` file.
```php
require_once("lib/stripe.php"); // relative to website's root directory
```
OR
```php
require_once(__DIR__ . "/../../lib/stripe.php"); // absolute, from a module folder
```
## Stage 1
Collect customer details on billing details screen
## Stage 2
Validate customer details

### If validation fails:
Show billing details form again along with any error messages

### If validation passes:
Store details in database

Create PaymentIntent using `stripe_create_payment_intent()`

**Example:**
```php
$paymentIntentData = array(
    'amount' => 1000, // in smallest currency unit, e.g. pence
    'currency' => 'gbp',
    'description' => 'Online donation to The Grey Havens Retirement Home',
    'metadata' => array(
        'donation_id' => 'ABC123',
        'callback_url' => 'https://mysite.com/donation/callback'
    ),
    'statement_descriptor' => 'Online Donation' // 5-24 characters
);
$paymentIntent = stripe_create_payment_intent($paymentIntentData);
```
_The `metadata` should include a value for `callback_url` in order to handle post-payment processing (see below for more detail); it is also useful to record an ID/reference for the payment (in this example, `donation_id`) for retrieving the relevant record for post-payment processing, and also to easily match up this record with the PaymentIntent in Stripe._

Show card details using `stripe_pi_card_details_individual_fields()`, passing in the client secret from PaymentIntent that’s just been created. 

**Example:**

```php
$formId = 'payment-form';
$successUrl = 'https://mysite.com/donation/success';
$billingDetails = array(
    'name' => 'Frodo Baggins', 
    'email' => 'frodo@bagend.com'
); // customer details would be populated from $_POST data from previous stage
$paymentIntent = stripe_create_payment_intent($paymentIntentData);
$cardDetailsHTML = stripe_pi_card_details_individual_fields($formId, $paymentIntent->client_secret, $billingDetails, $successUrl);

// echo $cardDetailsHTML
```

`stripe_pi_card_details_individual_fields()` also appends JavaScript to `$footerContent` which will handle the card payment (including SCA) on form submission, and on success will redirect to the specified success URL.
