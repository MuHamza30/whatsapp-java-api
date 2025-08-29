# Examples

```java
ExamplesController examplesController = client.getExamplesController();
```

## Class Name

`ExamplesController`

## Methods

* [Send Sample Text Message](../../doc/controllers/examples.md#send-sample-text-message)
* [Send Sample Shipping Confirmation Template](../../doc/controllers/examples.md#send-sample-shipping-confirmation-template)
* [Send Sample Issue Resolution Template](../../doc/controllers/examples.md#send-sample-issue-resolution-template)


# Send Sample Text Message

You need to create a message template before you can send one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation#step-1--create-template-using-the-whatsapp-manager) for more information. If your account is not verified yet, you can use one of our pre-approved templates.

To send a text-based message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `template`. Then, add a template object.

## Prerequisites

- You need to create a message template through [WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) or [BM API](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates#creating-message-templates)
- For an unverified account, we have already [pre-created message templates](https://www.facebook.com/business/help/722393685250070) for you to use.

## Message Objects

Message templates can contain the following `Message Objects`:

* [Template Object](#fb5ad9b7-7991-443a-a1b5-97fdc5731673)
* [Language Object](#d9272e38-c3db-458c-a23b-07953abc73a40)
* [Component Object](#8225365a-acb8-48c7-8e57-079dfc532865)
* [Parameter Object](#fe8db07c-27ad-49f3-bf33-472ee302c136)
* [Currency Object](#424b70af-ced8-456d-b1e1-1360c5afb9e9)
* [Date_Time Object](#ec955b05-7bd4-4273-ad87-ae755b580f6e)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendSampleTextMessage> sendSampleTextMessageAsync(
    final SendSampleTextMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSampleTextMessageRequest`](../../doc/models/send-sample-text-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendSampleTextMessage`](../../doc/models/send-sample-text-message.md)

## Example Usage

```java
SendSampleTextMessageRequest body = new SendSampleTextMessageRequest.Builder(
    "whatsapp",
    "{{Recipient-WA-ID}}",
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

examplesController.sendSampleTextMessageAsync(body, phoneNumberID).thenAccept(result -> {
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


# Send Sample Shipping Confirmation Template

```java
CompletableFuture<SendSampleShippingConfirmationTemplate> sendSampleShippingConfirmationTemplateAsync(
    final SendSampleShippingConfirmationTemplateRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSampleShippingConfirmationTemplateRequest`](../../doc/models/send-sample-shipping-confirmation-template-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendSampleShippingConfirmationTemplate`](../../doc/models/send-sample-shipping-confirmation-template.md)

## Example Usage

```java
SendSampleShippingConfirmationTemplateRequest body = new SendSampleShippingConfirmationTemplateRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template7.Builder(
        "sample_shipping_confirmation",
        new Language7.Builder(
            "en_US",
            "deterministic"
        )
        .build(),
        Arrays.asList(
            new Component20.Builder(
                "body",
                Arrays.asList(
                    new Parameters10.Builder(
                        "text",
                        "2"
                    )
                    .build()
                )
            )
            .build()
        )
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

examplesController.sendSampleShippingConfirmationTemplateAsync(body, phoneNumberID).thenAccept(result -> {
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


# Send Sample Issue Resolution Template

```java
CompletableFuture<DynamicResponse> sendSampleIssueResolutionTemplateAsync(
    final SendSampleIssueResolutionTemplateRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSampleIssueResolutionTemplateRequest`](../../doc/models/send-sample-issue-resolution-template-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

`DynamicResponse`

## Example Usage

```java
SendSampleIssueResolutionTemplateRequest body = new SendSampleIssueResolutionTemplateRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template8.Builder(
        "sample_issue_resolution",
        new Language7.Builder(
            "en_US",
            "deterministic"
        )
        .build(),
        Arrays.asList(
            new Component21.Builder(
                "body",
                Arrays.asList(
                    new Parameters10.Builder(
                        "text",
                        "*Mr. Jones*"
                    )
                    .build()
                )
            )
            .build(),
            new Component21.Builder(
                "button",
                Arrays.asList(
                    new Parameters10.Builder(
                        "text",
                        "Yes"
                    )
                    .build()
                )
            )
            .subType("quick_reply")
            .index(0)
            .build(),
            new Component21.Builder(
                "button",
                Arrays.asList(
                    new Parameters10.Builder(
                        "text",
                        "No"
                    )
                    .build()
                )
            )
            .subType("quick_reply")
            .index(1)
            .build()
        )
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

examplesController.sendSampleIssueResolutionTemplateAsync(body, phoneNumberID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

