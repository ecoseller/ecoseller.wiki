This comprehensive guide will provide you with all the necessary information to seamlessly extend ecoseller's functionality by leveraging external APIs. With the Notification API, you can effortlessly integrate your own systems and services to respond to specific events within the ecoseller platform, such as product save, order save, and more.

The ecoseller Notification API empowers you to enhance your ecoseller experience by enabling real-time communication and synchronization with external applications. By leveraging this API, you can ensure that your external systems stay up to date with the latest changes and events happening within ecoseller, allowing for a seamless and efficient workflow.

This documentation will walk you through the entire process of integrating the Notification API into your application. You'll learn how to configure endpoints and interpret the data sent by ecoseller. 

### Key Features of the ecoseller Notification API:

**Event-based Triggers:** The notifications API allows you to define specific events within ecoseller, such as "PRODUCT_SAVE" and "ORDER_SAVE". These events serve as triggers for the notifications.

**Multiple Notification Types:** The API supports various notification types, including "RECOMMENDERAPI", "HTTP", and "EMAIL". You can choose the appropriate type based on your integration requirements.

**Flexible Methods:** Each notification type can have different methods associated with it. For example, for the "RECOMMENDERAPI" type, the method "store_object" is used, while for the "HTTP" type, methods like "POST" are utilized.

**HTTP Integration:** The API allows you to send HTTP requests to external endpoints by specifying the URL. This enables seamless integration with other systems or services that can receive and process the notifications.

**Email Notifications:** With the "EMAIL" type, you can send email notifications related to specific events. In the given configuration file, the "send_order_confirmation" method is used to trigger the sending of an order confirmation email.
Customization: The JSON configuration file provides flexibility for customization. You can easily add or modify notification types, methods, and URLs based on your specific integration requirements.

**Expandable Event List:** The JSON configuration can be extended to include additional events and corresponding notifications. This allows you to adapt the API to match a wide range of events and actions within the ecoseller platform.

By leveraging these key features of the notifications API, you can extend the functionality of ecoseller by seamlessly integrating with external systems, such as recommender engines, HTTP-based APIs, and email services. This enables you to create powerful workflows and automate processes based on specific events occurring within ecoseller.


## Usage

### Configuring Notification API configuration
To configure your notifications, you need to edit provided JSON configurations in the Core component.

The provided configuration might look like this:
```JSON
{
    "PRODUCT_SAVE": [
        {
            "type": "RECOMMENDERAPI",
            "method": "store_object"
        },
        {
            "type": "HTTP",
            "method": "POST",
            "url": "http://example.com/api/product"
        }
    ],
    "ORDER_SAVE": [
        {
            "type": "HTTP",
            "method": "POST",
            "url": "http://example.com/api/order"
        },
        {
            "type": "EMAIL",
            "method": "send_order_confirmation"
        }
    ]
}
```

As you can see, for every trigger you can setup list of events that will be performed. There are multiple actions you can perform:

* `HTTP` type: this action requires to have `method` and `url` provided. As the title says, `method` is mean as an HTTP Method. You can use all methods utilized by [Python `requests` module](https://requests.readthedocs.io/en/latest/).

* `EMAIL` type: you can control sending e-mails using internal `email app`. Feel free to remove e-mail events that you don't want to be sent using the Django interface.

* `RECOMMENDER` type: if you don't want to use provided recommendation system feature, feel free to remove events providing data to the recommender.

We recommend to edit configuration JSON directly (core/config/notifications.json). However, you can define your custom one and installing it by setting `NOTIFICATIONS_CONFIG_PATH` as your environment variable. 


## TODO:

* List of triggers