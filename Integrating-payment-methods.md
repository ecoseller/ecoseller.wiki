This guide will walk you through the process of extending the Core application with new payment methods without encountering conflicts with the existing codebase. By following the provided guidelines and leveraging the system's flexible architecture, you'll be able to seamlessly integrate various online payment gateways into your ecoseller ecommerce platform.

Integrating online payment gateways into your ecommerce system offers numerous advantages. It allows your customers to securely make payments using their preferred payment methods, which can boost conversion rates and provide a seamless checkout experience. The ecoseller system's architecture has been designed to make the implementation of new payment methods straightforward, enabling you to expand your payment gateway options as your business grows.

## Payment Gateway Integration Process

To implement a new payment method within the ecoseller ecommerce system, you will need to follow these steps:

1. Choose the appropriate base class:
Your new payment method should inherit from either the `PayBySquareMethod` class or the `OnlinePaymentMethod` class. Both of these classes are derived from the `BasePaymentMethod` class and can be imported from `core.api.payments.modules.BasePaymentMethod`. Select the base class that aligns with the requirements of the payment gateway you are integrating. `PayBySquareMethod` is used in situations where it's neccessary to provide user payment QR code. On the other hand `OnlinePaymentMethod` is used for generating link for third party payment gateway where is user usually redirected.
**Note that classes inherited from `BasePaymentMethod` obtain instance of `Order` model (see `core.order.models`) on initialization. So you can freely access data of `Order` and `Cart`.**

2. Create a new payment method class:
In your codebase, create a new class that extends the chosen base class. Ideally put your code into separate file stored in `core/api/payments/modules`. Provide a meaningful name for the class that reflects the payment gateway you are integrating. For example, if integrating the "XYZ Gateway," you could name your class XYZGatewayMethod.
Implement the necessary methods:


### `PayBySquareMethod`
`PayBySquareMethod` is used to return Base64 encoded image and provide payment data such as IBAN, BIC, etc. In order to implement a payment method inherited from `PayBySquareMethod` you need to define two methods:

* `pay` - it's expected that this method return a dictonary containing two required keys.
* * `qr_code` - Base64 encoded image of the payment QR
* * `payment_data` - dictionary containing payment information stored in text with keys such as `amount`, `IBAN`, `payment_identification`, etc.
* `status` - method returning `PaymentStatus` (`core.api.payments.conf.PaymentStatus`). So for example - calling API of your bank and checking icomming payments.


### `OnlinePaymentMethod`
`OnlinePaymentMethod` is used to return payment link so that user can be redirected. In order to implement a payment method inherited from `OnlinePaymentMethod ` you need to define two methods:
* `pay` - it's expected that this method return a dictonary containing two required keys.
* * `payment_url` - link to the payment gateway (usually provided by the payment gateway API with `payment_id` in it).
* * `payment_id` - ID of the payment in the payment gateway
* `status` - method returning `PaymentStatus` (`core.api.payments.conf.PaymentStatus`). Usually implemented as a wrapper around payment gateway's status getter.


Examples:

```python
from .BasePaymentMethod import OnlinePaymentMethod, PayBySquareMethod
from ..conf import PaymentStatus


class TestGateway(OnlinePaymentMethod):
    def pay(self):
        return {"payment_url": "https://payment.url", "payment_id": "1234567890"}

    def status(self) -> PaymentStatus:
        """
        Moc status and return paid with some probability
        """
        import random

        if random.random() < 0.5:
            return PaymentStatus.PAID
        return PaymentStatus.PENDING

class BankTransfer(PayBySquareMethod):
    def pay(self):
        self.bic = self.kwargs.get("bic")
        self.iban = self.kwargs.get("iban")
        self.currency = self.kwargs.get("currency")
        self.variable_symbol = 123456789
        self.amount = 100

        return {
            "qr_code": "base64 encoded image",
            "payment_data": {
                "amount": self.amount,
                "currency": self.currency,
                "variable_symbol": self.variable_symbol,
                "iban": self.iban,
                "bic": self.bic,
            },
        }

    def status(self) -> PaymentStatus:
        """
        Mock status and return paid with some probability
        """
        import random

        if random.random() < 0.5:
            return PaymentStatus.PAID
        return PaymentStatus.PENDING

```

3. Registering payment method in the `Core`
In order to let the `Core` know about your payment methods, you need to define JSON configuration file. This file can be stored anywhere within accessible space for the `core`. However, to keep ecoseller practices, we recommend to store this file in `core/config/payments.json` (default path). Your custom path must be stored in the `PAYMENT_CONFIG_PATH` environment variable.

It's a dictionary containing unique identifiers of payment methods. Those identifiers are up to you, the only requirement is that you keep the unique constraint and that the name makes somehow sense. You will use this name also in the `dashboard` to link the payment method with your backend implementation.

Every payment method is required to have `implementation` key which is in the format `{module}.{class}`, so for example `api.payments.modules.BankTransfer.BankTransfer` or `api.payments.modules.TestGateway.TestGateway`. You can use optional key `kwargs` (keyword arguments) into which you can store everything constant that you want to access in the `BasePaymentMethod` implementation (it's stored into `self.kwargs` variable 😉). Usually this is used to pass your IBAN, ... into `PayBySquareMethod` or public key or path to public certificate into `OnlinePaymentMethod `.

Example:

```JSON
{
    "BANKTRANSFER_EUR": {
        "implementation": "api.payments.modules.BankTransfer.BankTransfer",
        "kwargs": {
            "currency": "EUR",
            "bankName": "Deutsche Bank",
            "accountNumber": "DE12500105170648489890",
            "swiftCode": "DEUTDEDBBER"
        }
    },
    "BANKTRANSFER_CZK": {
        "implementation": "api.payments.modules.BankTransfer.BankTransfer",
        "kwargs": {
            "currency": "CZK",
            "bankName": "CŠOB",
            "accountNumber": "CZ5855000000001265098001",
            "swiftCode": "CEKOCZPP"
        }
    },
    "TEST_API": {
        "implementation": "api.payments.modules.TestGateway.TestGateway",
        "kwargs": {
            "merchant": "123456",
            "secret": "1234567890abcdef1234567890abcdef",
            "url": "https://payments.comgate.cz/v1.0/"
        }
    }
}
```

4. Binding payment method to the implementation
So you have your payment method implementation ready and want to bind to your payment method object. On the `PaymentMethodCountry` model is a field ready for this situation. There're two ways to do it:

* **Using dashboard:** Navigate to the detail of payment method (Cart/Payment Methods) in the dashboard, scroll to _Country variants_ and set `API Request` for required country variant.

* **Using direct database access:** Find `cart_paymentmethodcountry` table in your database and set `api_request` field for the specific row the the value which you used as unique identifier of your payment method in the `JSON` config. So for example `BANKTRANSFER_CZK`. However direct database access is not recommended.


5. Now you only need to process the data correctly on the storefront and you're ready to go. So either redirect you user automatically, show the payment square or do something else. We tried to make it generic so that it's not anyhow limiting for your specific use-case.

## Recommendations
Because online payments are crucial part for customer's safety and comfort, we recommend to use online payment gateways that are known to the users in specific country. For example, don't use czech payment gateway for german customers and vice-versa. Use something that your customers know and are familiar with. Due to that we decided that we will allow to bind payment method implementation to every country variant.

