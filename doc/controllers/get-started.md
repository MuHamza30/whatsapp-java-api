# Get Started

```java
GetStartedController getStartedController = client.getGetStartedController();
```

## Class Name

`GetStartedController`

## Methods

* [Subscribe to Your WABA](../../doc/controllers/get-started.md#subscribe-to-your-waba)
* [Get Phone Number ID](../../doc/controllers/get-started.md#get-phone-number-id)
* [Register Phone Number](../../doc/controllers/get-started.md#register-phone-number)
* [Send Test Message](../../doc/controllers/get-started.md#send-test-message)
* [Debug Access Token](../../doc/controllers/get-started.md#debug-access-token)


# Subscribe to Your WABA

To make sure you receive notifications for your account you need to subscribe your app to your WABA.

#### Response

If your request is successful, all Webhook events for the phone numbers under this account are sent to your configured Webhooks endpoint.

```java
CompletableFuture<SubscribeToYourWABA> subscribeToYourWABAAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`SubscribeToYourWABA`](../../doc/models/subscribe-to-your-waba.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

getStartedController.subscribeToYourWABAAsync(wABAID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "success": "true"
}
```


# Get Phone Number ID

To send messages, you need to register the phone number you want to use. This is the business phone number we mentioned in [Set up Assets](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started#set-up-assets).

Before you can proceed to registration, you need to find that phone number’s ID.

#### Response

If the request is successful, the response includes all phone numbers connected to your WABA.

Save the ID for the phone number you want to register. For more information about this endpoint, see [Read Phone Numbers](https://developers.facebook.com/docs/whatsapp/business-management-api/phone-numbers).

#### Migration Exception

If you are migrating a phone number from the On-Premises API to the Cloud API, there are extra steps you need to perform before registering a phone number with the Cloud API. For more information regarding the full process, see [Migrate Between On-Premises and Cloud API](#79b8156b-8c83-4db9-94ac-dd9aaaa67390).

To get your phone number’s ID, make the following API call:

```java
CompletableFuture<GetPhoneNumberID> getPhoneNumberIDAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`GetPhoneNumberID`](../../doc/models/get-phone-number-id.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

getStartedController.getPhoneNumberIDAsync(wABAID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "data": [
    {
      "verified_name": "Jasper's Market",
      "display_phone_number": "+1 631-555-5555",
      "id": "1906385232743451",
      "quality_rating": "GREEN"
    },
    {
      "verified_name": "Jasper's Ice Cream",
      "display_phone_number": "+1 631-555-5556",
      "id": "1913623884432103",
      "quality_rating": "NA"
    }
  ]
}
```


# Register Phone Number

With your phone number’s ID in hand, you can register it. In the registration API call, you perform two actions at the same time:

1. Register the phone.
2. Enable [two-step verification](https://faq.whatsapp.com/general/verification/about-two-step-verification) by setting a 6-digit registration code — you must set this code on your end. Save and memorize this code as it can be requested later. **Setting up two-factor authentication is a requirement to use the Cloud API.**

**Embedded Signup Users**

A phone number **must** be registered within 14 days after going through the Embedded Signup flow. If the phone number is not registered during that window, the phone number must go through the Embedded Signup flow again prior to registration.

```java
CompletableFuture<RegisterPhoneNumber> registerPhoneNumberAsync(
    final RegisterPhoneNumberRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterPhoneNumberRequest`](../../doc/models/register-phone-number-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`RegisterPhoneNumber`](../../doc/models/register-phone-number.md)

## Example Usage

```java
RegisterPhoneNumberRequest body = new RegisterPhoneNumberRequest.Builder(
    "whatsapp",
    "6-digit-pin"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

getStartedController.registerPhoneNumberAsync(body, phoneNumberID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "success": "true"
}
```


# Send Test Message

```java
CompletableFuture<SendTestMessage> sendTestMessageAsync(
    final SendTestMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTestMessageRequest`](../../doc/models/send-test-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendTestMessage`](../../doc/models/send-test-message.md)

## Example Usage

```java
SendTestMessageRequest body = new SendTestMessageRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template.Builder(
        "hello_world",
        new Language.Builder(
            "en_US"
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

getStartedController.sendTestMessageAsync(body, phoneNumberID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Debug Access Token

```java
CompletableFuture<Void> debugAccessTokenAsync(
    final String inputToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `inputToken` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String inputToken = "{{User-Access-Token}}";

getStartedController.debugAccessTokenAsync(inputToken).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

