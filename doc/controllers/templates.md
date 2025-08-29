# Templates

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)

```java
TemplatesController templatesController = client.getTemplatesController();
```

## Class Name

`TemplatesController`

## Methods

* [Get Template by ID Default Fields](../../doc/controllers/templates.md#get-template-by-id-default-fields)
* [Get Template by Name Default Fields](../../doc/controllers/templates.md#get-template-by-name-default-fields)
* [Get All Templates Default Fields](../../doc/controllers/templates.md#get-all-templates-default-fields)
* [Get Namespace](../../doc/controllers/templates.md#get-namespace)
* [Create Authentication Template W OTP Copy Code Button](../../doc/controllers/templates.md#create-authentication-template-w-otp-copy-code-button)
* [Create Authentication Template W OTP One-Tap Autofill Button](../../doc/controllers/templates.md#create-authentication-template-w-otp-one-tap-autofill-button)
* [Create Catalog Template](../../doc/controllers/templates.md#create-catalog-template)
* [Create Multi-Product Message Template](../../doc/controllers/templates.md#create-multi-product-message-template)
* [Create Template W Text Header Text Body Text Footer and 2 Quick Reply Buttons](../../doc/controllers/templates.md#create-template-w-text-header-text-body-text-footer-and-2-quick-reply-buttons)
* [Create Template W Image Header Text Body Text Footer and 2 Call-to-Action Buttons](../../doc/controllers/templates.md#create-template-w-image-header-text-body-text-footer-and-2-call-to-action-buttons)
* [Create Template W Location Header Text Body Text Footer and a Website Buttons](../../doc/controllers/templates.md#create-template-w-location-header-text-body-text-footer-and-a-website-buttons)
* [Create Template W Document Header Text Body a Phone Number Button and a URL Button](../../doc/controllers/templates.md#create-template-w-document-header-text-body-a-phone-number-button-and-a-url-button)
* [Edit Template](../../doc/controllers/templates.md#edit-template)
* [Delete Template by Name](../../doc/controllers/templates.md#delete-template-by-name)
* [Delete Template by ID](../../doc/controllers/templates.md#delete-template-by-id)


# Get Template by ID Default Fields

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Message Template](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-hsm/)

```java
CompletableFuture<ExampleResponse4> getTemplateByIDDefaultFieldsAsync()
```

## Response Type

[`ExampleResponse4`](../../doc/models/example-response-4.md)

## Example Usage

```java
templatesController.getTemplateByIDDefaultFieldsAsync().thenAccept(result -> {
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
  "name": "2023_april_promo",
  "components": [
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "Fall Sale"
    },
    {
      "type": "BODY",
      "text": "Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!",
      "example": {
        "body_text": [
          [
            "Mark",
            "FALL25"
          ]
        ]
      }
    },
    {
      "type": "FOOTER",
      "text": "Not interested in any of our sales? Tap Stop Promotions"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "Stop promotions"
        }
      ]
    }
  ],
  "language": "en_US",
  "status": "APPROVED",
  "category": "MARKETING",
  "id": "920070352646140"
}
```


# Get Template by Name Default Fields

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse5> getTemplateByNameDefaultFieldsAsync(
    final String name,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Query, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse5`](../../doc/models/example-response-5.md)

## Example Usage

```java
String name = "<TEMPLATE_NAME>";
String wABAID = "WABA-ID2";

templatesController.getTemplateByNameDefaultFieldsAsync(name, wABAID).thenAccept(result -> {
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
      "name": "2023_april_promo",
      "components": [
        {
          "type": "HEADER",
          "format": "TEXT",
          "text": "Fall Sale"
        },
        {
          "type": "BODY",
          "text": "Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!",
          "example": {
            "body_text": [
              [
                "Mark",
                "FALL25"
              ]
            ]
          }
        },
        {
          "type": "FOOTER",
          "text": "Not interested in any of our sales? Tap Stop Promotions"
        },
        {
          "type": "BUTTONS",
          "buttons": [
            {
              "type": "QUICK_REPLY",
              "text": "Stop promotions"
            }
          ]
        }
      ],
      "language": "en_US",
      "status": "REJECTED",
      "category": "MARKETING",
      "id": "920070352646140"
    }
  ],
  "paging": {
    "cursors": {
      "before": "MAZDZD",
      "after": "MjQZD"
    }
  }
}
```


# Get All Templates Default Fields

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse6> getAllTemplatesDefaultFieldsAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse6`](../../doc/models/example-response-6.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

templatesController.getAllTemplatesDefaultFieldsAsync(wABAID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Namespace

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse7> getNamespaceAsync(
    final String fields,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse7`](../../doc/models/example-response-7.md)

## Example Usage

```java
String fields = "message_template_namespace";
String wABAID = "WABA-ID2";

templatesController.getNamespaceAsync(fields, wABAID).thenAccept(result -> {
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
  "message_template_namespace": "58e6d318_b627_4112_b9c7_2961197553ea",
  "id": "104996122399160"
}
```


# Create Authentication Template W OTP Copy Code Button

- Guide: [Authentication Templates with OTP Buttons](https://developers.facebook.com/docs/whatsapp/business-management-api/authentication-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createAuthenticationTemplateWOTPCopyCodeButtonAsync(
    final CreateAuthenticationTemplateWOTPCopyCodeButtonRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAuthenticationTemplateWOTPCopyCodeButtonRequest`](../../doc/models/create-authentication-template-wotp-copy-code-button-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateAuthenticationTemplateWOTPCopyCodeButtonRequest body = new CreateAuthenticationTemplateWOTPCopyCodeButtonRequest.Builder(
    "authentication_code_copy_code_button",
    "en_US",
    "AUTHENTICATION",
    Arrays.asList(
        new Component7.Builder(
            "BODY"
        )
        .addSecurityRecommendation(true)
        .build(),
        new Component7.Builder(
            "FOOTER"
        )
        .codeExpirationMinutes(10)
        .build(),
        new Component7.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button4.Builder(
                    "OTP",
                    "COPY_CODE",
                    "Copy Code"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createAuthenticationTemplateWOTPCopyCodeButtonAsync(body, wABAID).thenAccept(result -> {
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
  "id": "1473688840035974",
  "status": "APPROVED",
  "category": "AUTHENTICATION"
}
```


# Create Authentication Template W OTP One-Tap Autofill Button

- Guide: [Authentication Templates with OTP Buttons](https://developers.facebook.com/docs/whatsapp/business-management-api/authentication-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createAuthenticationTemplateWOTPOneTapAutofillButtonAsync(
    final CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest`](../../doc/models/create-authentication-template-wotp-one-tap-autofill-button-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest body = new CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest.Builder(
    "authentication_code_autofill_button",
    "en_US",
    "AUTHENTICATION",
    Arrays.asList(
        new Component8.Builder(
            "BODY"
        )
        .addSecurityRecommendation(true)
        .build(),
        new Component8.Builder(
            "FOOTER"
        )
        .codeExpirationMinutes(10)
        .build(),
        new Component8.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button5.Builder(
                    "OTP",
                    "ONE_TAP",
                    "Copy Code",
                    "Autofill",
                    "com.example.luckyshrub",
                    "K8a%2FAINcGX7"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createAuthenticationTemplateWOTPOneTapAutofillButtonAsync(body, wABAID).thenAccept(result -> {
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
  "id": "771761447905391",
  "status": "APPROVED",
  "category": "AUTHENTICATION"
}
```


# Create Catalog Template

- Guide: [Catalog Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates/catalog-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createCatalogTemplateAsync(
    final CreateCatalogTemplateRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCatalogTemplateRequest`](../../doc/models/create-catalog-template-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateCatalogTemplateRequest body = new CreateCatalogTemplateRequest.Builder(
    "intro_catalog_offer",
    "en_US",
    "MARKETING",
    Arrays.asList(
        new Component9.Builder(
            "BODY"
        )
        .text("Now shop for your favourite products right here on WhatsApp! Get Rs {{1}} off on all orders above {{2}}Rs! Valid for your first {{3}} orders placed on WhatsApp!")
        .example(new Example.Builder(
                Arrays.asList(
                    Arrays.asList(
                        "100",
                        "400",
                        "3"
                    )
                )
            )
            .build())
        .build(),
        new Component9.Builder(
            "FOOTER"
        )
        .text("Best grocery deals on WhatsApp!")
        .build(),
        new Component9.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button1.Builder(
                    "CATALOG",
                    "View catalog"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createCatalogTemplateAsync(body, wABAID).thenAccept(result -> {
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
  "category": "MARKETING",
  "id": "188720130491317",
  "status": "PENDING"
}
```


# Create Multi-Product Message Template

- Guide: [Multi-Product Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates/mpm-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createMultiProductMessageTemplateAsync(
    final CreateMultiProductMessageTemplateRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateMultiProductMessageTemplateRequest`](../../doc/models/create-multi-product-message-template-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateMultiProductMessageTemplateRequest body = new CreateMultiProductMessageTemplateRequest.Builder(
    "abandoned_cart",
    "en_US",
    "MARKETING",
    Arrays.asList(
        new Component10.Builder(
            "HEADER"
        )
        .format("TEXT")
        .text("Forget something {{1}}?")
        .example(new Example4.Builder()
                .headerText(Arrays.asList(
                    "Pablo"
                ))
                .build())
        .build(),
        new Component10.Builder(
            "BODY"
        )
        .text("Looks like you left some items in your cart! Use code {{1}} and you can get 10% off of all of them!")
        .example(new Example4.Builder()
                .bodyText(Arrays.asList(
                    Arrays.asList(
                        "10OFF"
                    )
                ))
                .build())
        .build(),
        new Component10.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button1.Builder(
                    "MPM",
                    "View items"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createMultiProductMessageTemplateAsync(body, wABAID).thenAccept(result -> {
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
  "id": "1986030731777856",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Template W Text Header Text Body Text Footer and 2 Quick Reply Buttons

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsAsync(
    final CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest`](../../doc/models/create-template-w-text-header-text-body-text-footer-and-2-quick-reply-buttons-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest body = new CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest.Builder(
    "seasonal_promotion_text_only",
    "en",
    "MARKETING",
    Arrays.asList(
        new Component10.Builder(
            "HEADER"
        )
        .format("TEXT")
        .text("Our {{1}} is on!")
        .example(new Example4.Builder()
                .headerText(Arrays.asList(
                    "Summer Sale"
                ))
                .build())
        .build(),
        new Component10.Builder(
            "BODY"
        )
        .text("Shop now through {{1}} and use code {{2}} to get {{3}} off of all merchandise.")
        .example(new Example4.Builder()
                .bodyText(Arrays.asList(
                    Arrays.asList(
                        "the end of August",
                        "25OFF",
                        "25%"
                    )
                ))
                .build())
        .build(),
        new Component10.Builder(
            "FOOTER"
        )
        .text("Use the buttons below to manage your marketing subscriptions")
        .build(),
        new Component10.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button1.Builder(
                    "QUICK_REPLY",
                    "Unsubcribe from Promos"
                )
                .build(),
                new Button1.Builder(
                    "QUICK_REPLY",
                    "Unsubscribe from All"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsAsync(body, wABAID).thenAccept(result -> {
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
  "id": "1627019861106475",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Template W Image Header Text Body Text Footer and 2 Call-to-Action Buttons

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsAsync(
    final CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest`](../../doc/models/create-template-w-image-header-text-body-text-footer-and-2-call-to-action-buttons-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest body = new CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest.Builder(
    "limited_time_offer_tuscan_getaway_2023",
    "en_US",
    "MARKETING",
    Arrays.asList(
        new Component12.Builder(
            "HEADER"
        )
        .format("IMAGE")
        .example(new Example6.Builder()
                .headerHandle(Arrays.asList(
                    "4::aW..."
                ))
                .build())
        .build(),
        new Component12.Builder(
            "BODY"
        )
        .example(new Example6.Builder()
                .bodyText(Arrays.asList(
                    Arrays.asList(
                        "Mark",
                        "Tuscan Getaway package",
                        "800"
                    )
                ))
                .build())
        .text("Hi {{1}}! For a limited time only you can get our {{2}} for as low as {{3}}. Tap the Offer Details button for more information.")
        .build(),
        new Component12.Builder(
            "FOOTER"
        )
        .text("Offer valid until May 31, 2023")
        .build(),
        new Component12.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button9.Builder(
                    "PHONE_NUMBER",
                    "Call"
                )
                .phoneNumber("15550051310")
                .build(),
                new Button9.Builder(
                    "URL",
                    "Shop Now"
                )
                .url("https://www.examplesite.com/shop?promo={{1}}")
                .example(Arrays.asList(
                        "summer2023"
                    ))
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsAsync(body, wABAID).thenAccept(result -> {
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
  "id": "558456123149285",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Template W Location Header Text Body Text Footer and a Website Buttons

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsAsync(
    final CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest`](../../doc/models/create-template-w-location-header-text-body-text-footer-and-a-website-buttons-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest body = new CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest.Builder(
    "order_delivery_update",
    "en_US",
    "UTILITY",
    Arrays.asList(
        new Component4.Builder(
            "HEADER"
        )
        .format("LOCATION")
        .build(),
        new Component4.Builder(
            "BODY"
        )
        .text("Good news {{1}}! Your order #{{2}} is on its way to the location above. Thank you for your order!")
        .example(new Example.Builder(
                Arrays.asList(
                    Arrays.asList(
                        "Mark",
                        "566701"
                    )
                )
            )
            .build())
        .build(),
        new Component4.Builder(
            "FOOTER"
        )
        .text("To stop receiving delivery updates, tap the button below.")
        .build(),
        new Component4.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button1.Builder(
                    "QUICK_REPLY",
                    "Stop Delivery Updates"
                )
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsAsync(body, wABAID).thenAccept(result -> {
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
  "id": "1667192013751005",
  "status": "PENDING",
  "category": "UTILITY"
}
```


# Create Template W Document Header Text Body a Phone Number Button and a URL Button

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse8> createTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonAsync(
    final CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest body,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest`](../../doc/models/create-template-w-document-header-text-body-a-phone-number-button-and-aurl-button-request.md) | Body, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse8`](../../doc/models/example-response-8.md)

## Example Usage

```java
CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest body = new CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest.Builder(
    "order_confirmation",
    "en_US",
    "UTILITY",
    Arrays.asList(
        new Component14.Builder(
            "HEADER"
        )
        .format("DOCUMENT")
        .example(new Example6.Builder()
                .headerHandle(Arrays.asList(
                    "4::YXBwbGljYXRpb24vcGRm:ARZVv4zuogJMxmAdS3_6T4o_K4ll2806avA7rWpikisTzYPsXXUeKk0REjS-hIM1rYrizHD7rQXj951TKgUFblgd_BDWVROCwRkg9Vhjj-cHNQ:e:1681237341:634974688087057:100089620928913:ARa1ZDhwbLZM3EENeeg"
                ))
                .build())
        .build(),
        new Component14.Builder(
            "BODY"
        )
        .example(new Example6.Builder()
                .bodyText(Arrays.asList(
                    Arrays.asList(
                        "Mark",
                        "860198-230332"
                    )
                ))
                .build())
        .text("Thank you for your order, {{1}}! Your order number is {{2}}. Tap the PDF linked above to view your receipt. If you have any questions, please use the buttons below to contact support. Thanks again!")
        .build(),
        new Component14.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button11.Builder(
                    "PHONE_NUMBER",
                    "Call"
                )
                .phoneNumber("16467043595")
                .build(),
                new Button11.Builder(
                    "URL",
                    "Contact Support"
                )
                .url("https://www.examplesite.com/support")
                .build()
            ))
        .build()
    )
)
.build();

String wABAID = "WABA-ID2";

templatesController.createTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonAsync(body, wABAID).thenAccept(result -> {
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
  "id": "1689556908129832",
  "status": "PENDING",
  "category": "UTILITY"
}
```


# Edit Template

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Message Template](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-hsm/)

```java
CompletableFuture<ExampleResponse16> editTemplateAsync(
    final EditTemplateRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`EditTemplateRequest`](../../doc/models/edit-template-request.md) | Body, Required | - |

## Response Type

[`ExampleResponse16`](../../doc/models/example-response-16.md)

## Example Usage

```java
EditTemplateRequest body = new EditTemplateRequest.Builder(
    "2023_april_promo",
    Arrays.asList(
        new Component4.Builder(
            "HEADER"
        )
        .format("TEXT")
        .text("Fall Sale")
        .build(),
        new Component4.Builder(
            "BODY"
        )
        .text("Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!")
        .example(new Example.Builder(
                Arrays.asList(
                    Arrays.asList(
                        "Mark",
                        "FALL25"
                    )
                )
            )
            .build())
        .build(),
        new Component4.Builder(
            "FOOTER"
        )
        .text("Not interested in any of our sales? Tap Stop Promotions")
        .build(),
        new Component4.Builder(
            "BUTTONS"
        )
        .buttons(Arrays.asList(
                new Button1.Builder(
                    "QUICK_REPLY",
                    "Stop promotions"
                )
                .build()
            ))
        .build()
    ),
    "en_US",
    "MARKETING"
)
.build();

templatesController.editTemplateAsync(body).thenAccept(result -> {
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


# Delete Template by Name

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse16> deleteTemplateByNameAsync(
    final String name,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Query, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse16`](../../doc/models/example-response-16.md)

## Example Usage

```java
String name = "<TEMPLATE_NAME>";
String wABAID = "WABA-ID2";

templatesController.deleteTemplateByNameAsync(name, wABAID).thenAccept(result -> {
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


# Delete Template by ID

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```java
CompletableFuture<ExampleResponse16> deleteTemplateByIDAsync(
    final String hsmId,
    final String name,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hsmId` | `String` | Query, Required | Template ID |
| `name` | `String` | Query, Required | Template name |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse16`](../../doc/models/example-response-16.md)

## Example Usage

```java
String hsmId = "<HSM_ID>";
String name = "<NAME>";
String wABAID = "WABA-ID2";

templatesController.deleteTemplateByIDAsync(hsmId, name, wABAID).thenAccept(result -> {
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

