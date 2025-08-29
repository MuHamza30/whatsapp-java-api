# Q Rcodes

```java
QRcodesController qRcodesController = client.getQRcodesController();
```

## Class Name

`QRcodesController`

## Methods

* [Get QR Code](../../doc/controllers/q-rcodes.md#get-qr-code)
* [Get All QR Codes Default Fields](../../doc/controllers/q-rcodes.md#get-all-qr-codes-default-fields)
* [Get All QR Codes Specific Fields](../../doc/controllers/q-rcodes.md#get-all-qr-codes-specific-fields)
* [Get QR Code SVG Image URL](../../doc/controllers/q-rcodes.md#get-qr-code-svg-image-url)
* [Get QR Code PNG Image URL](../../doc/controllers/q-rcodes.md#get-qr-code-png-image-url)
* [Create QR Code](../../doc/controllers/q-rcodes.md#create-qr-code)
* [Update Message QR Code](../../doc/controllers/q-rcodes.md#update-message-qr-code)
* [Delete QR Code](../../doc/controllers/q-rcodes.md#delete-qr-code)


# Get QR Code

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse21> getQRCodeAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse21`](../../doc/models/example-response-21.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

qRcodesController.getQRCodeAsync(phoneNumberID).thenAccept(result -> {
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
      "code": "ANED2T5QRU7HG1",
      "prefilled_message": "Show me Cyber Monday deals!",
      "deep_link_url": "https://wa.me/message/ANED2T5QRU7HG1"
    }
  ]
}
```


# Get All QR Codes Default Fields

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse21> getAllQRCodesDefaultFieldsAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse21`](../../doc/models/example-response-21.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

qRcodesController.getAllQRCodesDefaultFieldsAsync(phoneNumberID).thenAccept(result -> {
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
      "code": "5QBPAD2DC6L5A1",
      "prefilled_message": "Show me Cyber Tuesday deals!",
      "deep_link_url": "https://wa.me/message/5QBPAD2DC6L5A1"
    },
    {
      "code": "ANED2T5QRU7HG1",
      "prefilled_message": "Show me Cyber Monday deals!",
      "deep_link_url": "https://wa.me/message/ANED2T5QRU7HG1"
    },
    {
      "code": "WOMVT6TJ2BP7A1",
      "prefilled_message": "Tell me more about your production workshop",
      "deep_link_url": "https://wa.me/message/WOMVT6TJ2BP7A1"
    }
  ]
}
```


# Get All QR Codes Specific Fields

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse23> getAllQRCodesSpecificFieldsAsync(
    final String fields,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | .format can be SVG or PNG |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse23`](../../doc/models/example-response-23.md)

## Example Usage

```java
String fields = "code,prefilled_message,qr_image_url.format(SVG)";
String phoneNumberID = "Phone-Number-ID6";

qRcodesController.getAllQRCodesSpecificFieldsAsync(fields, phoneNumberID).thenAccept(result -> {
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
      "code": "5QBPAD2DC6L5A1",
      "prefilled_message": "Show me Cyber Tuesday deals!",
      "qr_image_url": "https://scontent-iad3-2.xx.fbcdn.net/m1/v/t6/An_CaBAHoMypun-kUZsZ88eIZjmnyD0deR9jzkE0BAIjUN_irRtfWqrwFo1fj6uZCbVss_DmlCPf121K_Ik8k-r-Mc9tEaWnD2nNX4YcrVPXW97-EtSR4ISGmaYNjNg0s5n08DtkYwh5?ccb=10-5&oh=00_AfCr-w29t9Qfe66xM5H9dJu2SKKBVJmXfC2WatMB_m1FNQ&oe=64DCF088&_nc_sid=5a413f"
    },
    {
      "code": "ANED2T5QRU7HG1",
      "prefilled_message": "Show me Cyber Monday deals!",
      "qr_image_url": "https://scontent-iad3-2.xx.fbcdn.net/m1/v/t6/An-psFmLBls2NFXnhhkSVqwIHEqCTQoNKTLxxlOeci0Wbsukd2RLiwZalHrXwqT5RTFSzOhyw6OLvJJO0itaQtJI1BS2WkNcV67wR3GNx7ZX1tFSNCbpo1e6KPptKF1GbVGzmUfkgSPX?ccb=10-5&oh=00_AfD8UP3gI1a7r0swztpJJ9zcIoVDwX1m888-f-9MPMVTFA&oe=64DD0736&_nc_sid=5a413f"
    },
    {
      "code": "WOMVT6TJ2BP7A1",
      "prefilled_message": "Tell me more about your production workshop",
      "qr_image_url": "https://scontent-iad3-2.xx.fbcdn.net/m1/v/t6/An9kdIj-mOc6-m33Q103wyA8zeTsGizIhQ1Xg-rVaKzSIUUnz2azOlTNj2bjqhzomkdvN92Hz2yp4kgWrWhgUBFlT5aHLpc7mB9fu8MlD1QIxnQNE0Oby2L1yBO2TGmQy7i-wjhk_NwC?ccb=10-5&oh=00_AfAyxB3EVjmtOmnuizSVDTmr78SNAxxCJqn7MVEgkZ5dUQ&oe=64DCF966&_nc_sid=5a413f"
    }
  ]
}
```


# Get QR Code SVG Image URL

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse24> getQRCodeSVGImageURLAsync(
    final String fields,
    final String code,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `code` | `String` | Query, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse24`](../../doc/models/example-response-24.md)

## Example Usage

```java
String fields = "prefilled_message,deep_link_url,qr_image_url.format(SVG)";
String code = "<QR_CODE_ID>";
String phoneNumberID = "Phone-Number-ID6";

qRcodesController.getQRCodeSVGImageURLAsync(fields, code, phoneNumberID).thenAccept(result -> {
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
      "prefilled_message": "Tell me more about your event planning packages",
      "deep_link_url": "https://wa.me/message/FO7JXE4BG3RFG1",
      "qr_image_url": "https://scontent-iad3-1.xx.fbcdn.net/m1/v/t6/An_tlxnbh51qOQehAUw8o0lv9rIJm0PwPYsk4HCQkovoSsA_FT8WA56FVpe-lzURBxjngRUxWsHyMzvFb35K6DVrJGNqTsuWvjgL7G8K2SmHDsnnBiWqqm3GPmXlLWs9Ct_ok4tQM3YR?ccb=10-5&oh=00_AfBNcOAJ7gT1uXGqBfZFOv-wppQjBZFJAOJU59Ybe-V4sQ&oe=6455097A&_nc_sid=f36290"
    }
  ]
}
```


# Get QR Code PNG Image URL

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse24> getQRCodePNGImageURLAsync(
    final String fields,
    final String code,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `code` | `String` | Query, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse24`](../../doc/models/example-response-24.md)

## Example Usage

```java
String fields = "prefilled_message,deep_link_url,qr_image_url.format(PNG)";
String code = "<QR_CODE_ID>";
String phoneNumberID = "Phone-Number-ID6";

qRcodesController.getQRCodePNGImageURLAsync(fields, code, phoneNumberID).thenAccept(result -> {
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
      "prefilled_message": "Tell me more about your event planning packages",
      "deep_link_url": "https://wa.me/message/FO7JXE4BG3RFG1",
      "qr_image_url": "https://scontent-iad3-1.xx.fbcdn.net/m1/v/t6/An-H7T8OyTqO07lcRGHlKteuPMKDnx07nua3dGb4i560bVxDscweOV4KoKD_4wCDFoHR_C5LyVjxQISKPxwora1bbFhUEo2nA19ZPLBUVoQSmV12l1x-nuu312jKty-5rmojmde_a0g?ccb=10-5&oh=00_AfASq_vjojFza_9A-HDeRgHM3wZ8yjNprpYBjNKOn8RkSg&oe=64550A9E&_nc_sid=f36290"
    }
  ]
}
```


# Create QR Code

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse26> createQRCodeAsync(
    final CreateQRCodeRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateQRCodeRequest`](../../doc/models/create-qr-code-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse26`](../../doc/models/example-response-26.md)

## Example Usage

```java
CreateQRCodeRequest body = new CreateQRCodeRequest.Builder(
    "<PREFILLED_MESSAGE>",
    "<GENERATE_QR_IMAGE>"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

qRcodesController.createQRCodeAsync(body, phoneNumberID).thenAccept(result -> {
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
  "code": "ANED2T5QRU7HG1",
  "prefilled_message": "Show me Cyber Monday deals!",
  "deep_link_url": "https://wa.me/message/ANED2T5QRU7HG1",
  "qr_image_url": "https://scontent-iad3-2.xx.fbcdn.net/m1/v/t6/An-psFmLBls2NFXnhhkSVqwIHEqCTQoNKTLxxlOeci0Wbsukd2RLiwZalHrXwqT5RTFSzOhyw6OLvJJO0itaQtJI1BS2WkNcV67wR3GNx7ZX1tFSNCbpo1e6KPptKF1GbVGzmUfkgSPX?ccb=10-5&oh=00_AfAOAr6oRA2OKV_Ur3GUh4em57sACxUkfhXHsObiFrxOsA&oe=64DCCEF6&_nc_sid=5a413f"
}
```


# Update Message QR Code

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse27> updateMessageQRCodeAsync(
    final UpdateMessageQRCodeRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateMessageQRCodeRequest`](../../doc/models/update-message-qr-code-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse27`](../../doc/models/example-response-27.md)

## Example Usage

```java
UpdateMessageQRCodeRequest body = new UpdateMessageQRCodeRequest.Builder(
    "<PREFILLED_MESSAGE>",
    "<CODE>"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

qRcodesController.updateMessageQRCodeAsync(body, phoneNumberID).thenAccept(result -> {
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
  "code": "WOMVT6TJ2BP7A1",
  "prefilled_message": "Tell me about your new workshops",
  "deep_link_url": "https://wa.me/message/WOMVT6TJ2BP7A1"
}
```


# Delete QR Code

- Guide: [QR Codes](https://developers.facebook.com/docs/whatsapp/business-management-api/qr-codes)
- Endpoint reference: [WhatsApp Business Phone Number > Message Qrdls](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/message_qrdls/)

```java
CompletableFuture<ExampleResponse16> deleteQRCodeAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse16`](../../doc/models/example-response-16.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

qRcodesController.deleteQRCodeAsync(phoneNumberID).thenAccept(result -> {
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

