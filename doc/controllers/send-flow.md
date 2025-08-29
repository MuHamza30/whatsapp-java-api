# Send Flow

```java
SendFlowController sendFlowController = client.getSendFlowController();
```

## Class Name

`SendFlowController`

## Methods

* [Send Draft Flow by Name](../../doc/controllers/send-flow.md#send-draft-flow-by-name)
* [Send Draft Flow by ID](../../doc/controllers/send-flow.md#send-draft-flow-by-id)
* [Send Published Flow by Name](../../doc/controllers/send-flow.md#send-published-flow-by-name)
* [Send Published Flow by ID](../../doc/controllers/send-flow.md#send-published-flow-by-id)
* [Create Flow Template Message by Name](../../doc/controllers/send-flow.md#create-flow-template-message-by-name)
* [Create Flow Template Message by Flow JSON](../../doc/controllers/send-flow.md#create-flow-template-message-by-flow-json)
* [Create Flow Template Message by ID](../../doc/controllers/send-flow.md#create-flow-template-message-by-id)
* [Send Flow Template Message](../../doc/controllers/send-flow.md#send-flow-template-message)


# Send Draft Flow by Name

Flow messages won't be delivered to unsupported WhatsApp versions

```java
CompletableFuture<SendDraftFlowByName> sendDraftFlowByNameAsync(
    final SendDraftFlowByNameRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDraftFlowByNameRequest`](../../doc/models/send-draft-flow-by-name-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendDraftFlowByName`](../../doc/models/send-draft-flow-by-name.md)

## Example Usage

```java
SendDraftFlowByNameRequest body = new SendDraftFlowByNameRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "individual",
    "interactive",
    new Interactive6.Builder(
        "flow",
        new Header.Builder(
            "text",
            "Not shown in draft mode"
        )
        .build(),
        new Body.Builder(
            "Not shown in draft mode"
        )
        .build(),
        new Footer.Builder(
            "Not shown in draft mode"
        )
        .build(),
        new Action7.Builder(
            "flow",
            new Parameters2.Builder(
                "3",
                "navigate",
                "<FLOW_TOKEN>",
                "{{Flow-Name}}",
                "Not shown in draft mode",
                "draft",
                new FlowActionPayload.Builder(
                    "<SCREEN_ID>",
                    new Data.Builder(
                        "<CUSTOM_VALUE>"
                    )
                    .build()
                )
                .build()
            )
            .build()
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

sendFlowController.sendDraftFlowByNameAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Send Draft Flow by ID

Flow messages won't be delivered to unsupported WhatsApp versions

```java
CompletableFuture<SendDraftFlowByID> sendDraftFlowByIDAsync(
    final SendDraftFlowByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDraftFlowByIDRequest`](../../doc/models/send-draft-flow-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendDraftFlowByID`](../../doc/models/send-draft-flow-by-id.md)

## Example Usage

```java
SendDraftFlowByIDRequest body = new SendDraftFlowByIDRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "individual",
    "interactive",
    new Interactive7.Builder(
        "flow",
        new Header.Builder(
            "text",
            "Not shown in draft mode"
        )
        .build(),
        new Body.Builder(
            "Not shown in draft mode"
        )
        .build(),
        new Footer.Builder(
            "Not shown in draft mode"
        )
        .build(),
        new Action8.Builder(
            "flow",
            new Parameters3.Builder(
                "3",
                "navigate",
                "<FLOW_TOKEN>",
                "{{Flow-ID}}",
                "Not shown in draft mode",
                "draft",
                new FlowActionPayload.Builder(
                    "<SCREEN_ID>",
                    new Data.Builder(
                        "<CUSTOM_VALUE>"
                    )
                    .build()
                )
                .build()
            )
            .build()
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

sendFlowController.sendDraftFlowByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Send Published Flow by Name

Flow messages won't be delivered to unsupported WhatsApp versions

```java
CompletableFuture<SendPublishedFlowByName> sendPublishedFlowByNameAsync(
    final SendPublishedFlowByNameRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendPublishedFlowByNameRequest`](../../doc/models/send-published-flow-by-name-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendPublishedFlowByName`](../../doc/models/send-published-flow-by-name.md)

## Example Usage

```java
SendPublishedFlowByNameRequest body = new SendPublishedFlowByNameRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "individual",
    "interactive",
    new Interactive8.Builder(
        "flow",
        new Header.Builder(
            "text",
            "<HEADER_TEXT>"
        )
        .build(),
        new Body.Builder(
            "<BODY_TEXT>"
        )
        .build(),
        new Footer.Builder(
            "<FOOTER_TEXT>"
        )
        .build(),
        new Action9.Builder(
            "flow",
            new Parameters4.Builder(
                "3",
                "navigate",
                "<FLOW_TOKEN>",
                "{{Flow-Name}}",
                "Open Flow!",
                new FlowActionPayload.Builder(
                    "<SCREEN_ID>",
                    new Data.Builder(
                        "<CUSTOM_VALUE>"
                    )
                    .build()
                )
                .build()
            )
            .build()
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

sendFlowController.sendPublishedFlowByNameAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Send Published Flow by ID

Flow messages won't be delivered to unsupported WhatsApp versions

```java
CompletableFuture<SendPublishedFlowByID> sendPublishedFlowByIDAsync(
    final SendPublishedFlowByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendPublishedFlowByIDRequest`](../../doc/models/send-published-flow-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendPublishedFlowByID`](../../doc/models/send-published-flow-by-id.md)

## Example Usage

```java
SendPublishedFlowByIDRequest body = new SendPublishedFlowByIDRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "individual",
    "interactive",
    new Interactive9.Builder(
        "flow",
        new Header.Builder(
            "text",
            "<HEADER_TEXT>"
        )
        .build(),
        new Body.Builder(
            "<BODY_TEXT>"
        )
        .build(),
        new Footer.Builder(
            "<FOOTER_TEXT>"
        )
        .build(),
        new Action10.Builder(
            "flow",
            new Parameters5.Builder(
                "3",
                "navigate",
                "<FLOW_TOKEN>",
                "{{Flow-ID}}",
                "Open Flow!",
                new FlowActionPayload.Builder(
                    "<SCREEN_ID>",
                    new Data.Builder(
                        "<CUSTOM_VALUE>"
                    )
                    .build()
                )
                .build()
            )
            .build()
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

sendFlowController.sendPublishedFlowByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Create Flow Template Message by Name

```java
CompletableFuture<CreateFlowTemplateMessageByName> createFlowTemplateMessageByNameAsync(
    final CreateFlowTemplateMessageByNameRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateFlowTemplateMessageByNameRequest`](../../doc/models/create-flow-template-message-by-name-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`CreateFlowTemplateMessageByName`](../../doc/models/create-flow-template-message-by-name.md)

## Example Usage

```java
CreateFlowTemplateMessageByNameRequest body = new CreateFlowTemplateMessageByNameRequest.Builder(
    "<TEMPLATE_NAME>",
    "en_US",
    "MARKETING",
    Arrays.asList(
        new Component16.Builder(
            "body"
        )
        .text("Check out this new offer")
        .build(),
        new Component16.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button13.Builder(
                    "FLOW",
                    "Check out this offer!",
                    "{{Flow-Name}}",
                    "<SCREEN_ID>",
                    "navigate"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

sendFlowController.createFlowTemplateMessageByNameAsync(body, wABAID).thenAccept(result -> {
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
  "id": "template-1",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Flow Template Message by Flow JSON

```java
CompletableFuture<CreateFlowTemplateMessageByFlowJSON> createFlowTemplateMessageByFlowJSONAsync(
    final CreateFlowTemplateMessageByFlowJSONRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateFlowTemplateMessageByFlowJSONRequest`](../../doc/models/create-flow-template-message-by-flow-json-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`CreateFlowTemplateMessageByFlowJSON`](../../doc/models/create-flow-template-message-by-flow-json.md)

## Example Usage

```java
CreateFlowTemplateMessageByFlowJSONRequest body = new CreateFlowTemplateMessageByFlowJSONRequest.Builder(
    "<TEMPLATE_NAME>",
    "en_US",
    "MARKETING",
    Arrays.asList(
        new Component17.Builder(
            "body"
        )
        .text("Check out this new offer")
        .build(),
        new Component17.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button14.Builder(
                    "FLOW",
                    "Check out this offer!",
                    "{\"version\":\"5.0\",\"screens\":[{\"id\":\"WELCOME_SCREEN\",\"layout\":{\"type\":\"SingleColumnLayout\",\"children\":[{\"type\":\"TextHeading\",\"text\":\"Hello World\"},{\"type\":\"Footer\",\"label\":\"Complete\",\"on-click-action\":{\"name\":\"complete\",\"payload\":{}}}]},\"title\":\"Welcome\",\"terminal\":true,\"success\":true,\"data\":{}}]}",
                    "WELCOME_SCREEN",
                    "navigate"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

sendFlowController.createFlowTemplateMessageByFlowJSONAsync(body, wABAID).thenAccept(result -> {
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
  "id": "template-1",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Flow Template Message by ID

```java
CompletableFuture<CreateFlowTemplateMessageByID> createFlowTemplateMessageByIDAsync(
    final CreateFlowTemplateMessageByIDRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateFlowTemplateMessageByIDRequest`](../../doc/models/create-flow-template-message-by-id-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`CreateFlowTemplateMessageByID`](../../doc/models/create-flow-template-message-by-id.md)

## Example Usage

```java
CreateFlowTemplateMessageByIDRequest body = new CreateFlowTemplateMessageByIDRequest.Builder(
    "<TEMPLATE_NAME>",
    "en_US",
    "MARKETING",
    Arrays.asList(
        new Component18.Builder(
            "body"
        )
        .text("Check out this new offer")
        .build(),
        new Component18.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button15.Builder(
                    "FLOW",
                    "Check out this offer!",
                    "{{Flow-ID}}",
                    "<SCREEN_ID>",
                    "navigate"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

sendFlowController.createFlowTemplateMessageByIDAsync(body, wABAID).thenAccept(result -> {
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
  "id": "template-1",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Send Flow Template Message

```java
CompletableFuture<SendFlowTemplateMessage> sendFlowTemplateMessageAsync(
    final SendFlowTemplateMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendFlowTemplateMessageRequest`](../../doc/models/send-flow-template-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendFlowTemplateMessage`](../../doc/models/send-flow-template-message.md)

## Example Usage

```java
SendFlowTemplateMessageRequest body = new SendFlowTemplateMessageRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template5.Builder(
        "<TEMPLATE_NAME>",
        new Language.Builder(
            "en_US"
        )
        .build(),
        Arrays.asList(
            new Component19.Builder(
                "button",
                "flow",
                "0",
                Arrays.asList(
                    new Parameters6.Builder(
                        "action",
                        new Action11.Builder(
                            "<FLOW_TOKEN>",
                            new FlowActionData.Builder(
                                "<CUSTOM_VALUE>"
                            )
                            .build()
                        )
                        .build()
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

sendFlowController.sendFlowTemplateMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```

