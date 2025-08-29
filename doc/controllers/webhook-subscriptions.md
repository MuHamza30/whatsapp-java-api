# Webhook Subscriptions

```java
WebhookSubscriptionsController webhookSubscriptionsController = client.getWebhookSubscriptionsController();
```

## Class Name

`WebhookSubscriptionsController`

## Methods

* [Subscribe to a WABA](../../doc/controllers/webhook-subscriptions.md#subscribe-to-a-waba)
* [Get All Subscriptions for a WABA](../../doc/controllers/webhook-subscriptions.md#get-all-subscriptions-for-a-waba)
* [Unsubscribe From a WABA](../../doc/controllers/webhook-subscriptions.md#unsubscribe-from-a-waba)
* [Override Callback URL](../../doc/controllers/webhook-subscriptions.md#override-callback-url)


# Subscribe to a WABA

Subscribe an app to a WhatsApp Business Account. For more information about subscribing to a WhatsApp Business Account, see [Subscribe to a WhatsApp Business Account](https://developers.facebook.com/docs/whatsapp/embedded-signup/webhooks#subscribe-to-a-whatsapp-business-account).

```java
CompletableFuture<SubscribeToAWABA> subscribeToAWABAAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`SubscribeToAWABA`](../../doc/models/subscribe-to-awaba.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

webhookSubscriptionsController.subscribeToAWABAAsync(wABAID).thenAccept(result -> {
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
  "success": true
}
```


# Get All Subscriptions for a WABA

To get a list of apps subscribed to Webhooks for a WABA, send a **GET** request to the **`subscribed_apps`** endpoint on the WABA:

```java
CompletableFuture<GetAllSubscriptionsForAWABA> getAllSubscriptionsForAWABAAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`GetAllSubscriptionsForAWABA`](../../doc/models/get-all-subscriptions-for-awaba.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

webhookSubscriptionsController.getAllSubscriptionsForAWABAAsync(wABAID).thenAccept(result -> {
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
      "whatsapp_business_api_data": {
        "link": "<APP1_LINK>",
        "name": "<APP1_NAME>",
        "id": "7234002551525653"
      }
    },
    {
      "whatsapp_business_api_data": {
        "link": "<APP2_LINK>",
        "name": "<APP2_LINK>",
        "id": "3736565603394103"
      }
    }
  ]
}
```


# Unsubscribe From a WABA

To unsubscribe your app from webhooks for a WhatsApp Business Account, send a **DELETE** request to the `/subscribed_apps/` endpoint on the WABA.

```java
CompletableFuture<UnsubscribeFromAWABA> unsubscribeFromAWABAAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`UnsubscribeFromAWABA`](../../doc/models/unsubscribe-from-awaba.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

webhookSubscriptionsController.unsubscribeFromAWABAAsync(wABAID).thenAccept(result -> {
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
  "success": true
}
```


# Override Callback URL

If you want to subscribe to Webhooks for multiple WhatsApp Business Accounts but want messages field Webhooks notifications to be sent to different callback URLs for each WABA, you can override the callback URL when subscribing to Webhooks for each WABA.

To do this, first verify that the alternate Webhook endpoint can receive and process Webhooks notifications. Then, subscribe to Webhooks for the WABA as your normally would, but include the alternate endpoint's callback URL along with its verification token as a JSON payload:

For more information, see [Overriding the Callback URL](https://developers.facebook.com/docs/whatsapp/embedded-signup/webhooks#overriding-the-callback-url).

```java
CompletableFuture<OverrideCallbackURL> overrideCallbackURLAsync(
    final OverrideCallbackURLRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`OverrideCallbackURLRequest`](../../doc/models/override-callback-url-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`OverrideCallbackURL`](../../doc/models/override-callback-url.md)

## Example Usage

```java
OverrideCallbackURLRequest body = new OverrideCallbackURLRequest.Builder(
    "<ALTERNATE_WEBHOOK_ENDPOINT_URL>",
    "<ALTERNATE_WEBOOK_ENDPOINT_VERIFICATION_TOKEN>"
)
.build();

String wABAID = "WABA-ID2";

webhookSubscriptionsController.overrideCallbackURLAsync(body, wABAID).thenAccept(result -> {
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
      "override_callback_uri": "https://alternate-endpoint-callback.com/webhook",
      "whatsapp_business_api_data": {
        "id": "670843887433847",
        "link": "https://www.facebook.com/games/?app_id=67084...",
        "name": "Jaspers Market"
      }
    }
  ]
}
```

