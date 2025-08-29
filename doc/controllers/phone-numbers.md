# Phone Numbers

```java
PhoneNumbersController phoneNumbersController = client.getPhoneNumbersController();
```

## Class Name

`PhoneNumbersController`

## Methods

* [Get Phone Numbers](../../doc/controllers/phone-numbers.md#get-phone-numbers)
* [Get Phone Number by ID](../../doc/controllers/phone-numbers.md#get-phone-number-by-id)
* [Get Display Name Status Beta](../../doc/controllers/phone-numbers.md#get-display-name-status-beta)
* [Get Phone Numbers With Filtering Beta](../../doc/controllers/phone-numbers.md#get-phone-numbers-with-filtering-beta)
* [Request Verification Code](../../doc/controllers/phone-numbers.md#request-verification-code)
* [Verify Code](../../doc/controllers/phone-numbers.md#verify-code)
* [Set Two-Step Verification Code](../../doc/controllers/phone-numbers.md#set-two-step-verification-code)


# Get Phone Numbers

This API returns all phone numbers in a WhatsApp Business Account specified by the **`{{WABA-ID}}`** value. Get the **`id`** value for the phone number you want to use to send messages with WhatsApp Business Cloud API.

#### Response Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`verified_name`**         | The verified name associated with the phone number.  |
| **`display_phone_number`**  | The string representation of the phone number.       |
| **`id`**                    | The ID associated with the phone number.                            |
| **`quality_rating`**        | The quality rating of the phone number based on how messages have been received by recipients in recent days. Valid values are: <br/><ul><li>**`Green`**: High Quality</li><li>**`Yellow`**: Medium Quality</li><li>**`Red`**: Low Quality</li><li>**`NA`**: Quality has not been determined</li></ul>  <br/>For more information relating to quality rating, see [About WhatsApp Business Account Message Quality Rating](https://www.facebook.com/business/help/896873687365001).                     |

```java
CompletableFuture<GetPhoneNumbers> getPhoneNumbersAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`GetPhoneNumbers`](../../doc/models/get-phone-numbers.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

phoneNumbersController.getPhoneNumbersAsync(wABAID).thenAccept(result -> {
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


# Get Phone Number by ID

When you query all the phone numbers for a WhatsApp Business Account, each phone number has an **`id`**. You can directly query for a phone number using this **`id`**.

#### Response Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`verified_name`**         | The verified name associated with the phone number.  |
| **`display_phone_number`**  | The string representation of the phone number.       |
| **`id`**                    | The ID associated with the phone number.                            |
| **`quality_rating`**        | The quality rating of the phone number based on how messages have been received by recipients in recent days. Valid values are: <br/><ul><li>**`Green`**: High Quality</li><li>**`Yellow`**: Medium Quality</li><li>**`Red`**: Low Quality</li><li>**`NA`**: Quality has not been determined</li></ul>  <br/>For more information relating to quality rating, see [About WhatsApp Business Account Message Quality Rating](https://www.facebook.com/business/help/896873687365001).                     |

```java
CompletableFuture<GetPhoneNumberByID> getPhoneNumberByIDAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`GetPhoneNumberByID`](../../doc/models/get-phone-number-by-id.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

phoneNumbersController.getPhoneNumberByIDAsync(phoneNumberID).thenAccept(result -> {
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
  "verified_name": "Jasper's Market",
  "display_phone_number": "+1 631-555-5555",
  "id": "1906385232743451",
  "quality_rating": "GREEN"
}
```


# Get Display Name Status Beta

Include **`fields=name_status`** as a query string parameter to get the status of a display name associated with a specific phone number. This field is currently in beta and not available to all developers.

```java
CompletableFuture<GetDisplayNameStatusBeta> getDisplayNameStatusBetaAsync(
    final String fields,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | The status of a display name associated with a specific phone number. The **`name_status`** value can be one of the following:<br><br>* `APPROVED`: The name has been approved. You can download your certificate now.<br>* `AVAILABLE_WITHOUT_REVIEW`: The certificate for the phone is available and display name is ready to use without review.<br>* `DECLINED`: The name has not been approved. You cannot download your certificate.<br>* `EXPIRED`: Your certificate has expired and can no longer be downloaded.<br>* `PENDING_REVIEW`: Your name request is under review. You cannot download your certificate.<br>  NONE: No certificate is available. |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`GetDisplayNameStatusBeta`](../../doc/models/get-display-name-status-beta.md)

## Example Usage

```java
String fields = "name_status";
String phoneNumberID = "Phone-Number-ID6";

phoneNumbersController.getDisplayNameStatusBetaAsync(fields, phoneNumberID).thenAccept(result -> {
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
  "id": "105954558954427",
  "name_status": "AVAILABLE_WITHOUT_REVIEW"
}
```


# Get Phone Numbers With Filtering Beta

- Guide: [Filter Phone Numbers](https://developers.facebook.com/docs/whatsapp/business-management-api/manage-phone-numbers#filter-phone-numbers)
- Endpoint reference: [WhatsApp Business Account > Phone Numbers](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/phone_numbers/)

```java
CompletableFuture<Void> getPhoneNumbersWithFilteringBetaAsync(
    final String fields,
    final List<Filtering> filtering,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `filtering` | [`List<Filtering>`](../../doc/models/filtering.md) | Query, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
String fields = "id,is_official_business_account,display_phone_number,verified_name";
List<Filtering> filtering = Arrays.asList(
    new Filtering.Builder(
        "account_mode",
        "EQUAL",
        "SANDBOX"
    )
    .build()
);

String wABAID = "WABA-ID2";

phoneNumbersController.getPhoneNumbersWithFilteringBetaAsync(fields, filtering, wABAID).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Request Verification Code

You need to verify the phone number you want to use to send messages to your customers. Phone numbers must be verified through SMS/voice call. The verification process can be done through the Graph API calls specified below.

To verify a phone number using Graph API, make a **POST** request to **`{{PHONE_NUMBER_ID}}/request_code`**. In your call, include your chosen verification method and locale. You need to authenticate yourself using **{{User-Access-Token}}** (This is automatically done for you in the **`Request Verification Code`** request).

#### Request Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`code_method`**         | **Required**.<br/>Specifies the method for verification. Supported options are: `SMS` or `VOICE`.  |
| **`locale`**         | **Required**.<br/>Specifies your locale. For instance: `"en_US"`.  |

#### Response

After a successful call to **`Request Verification Code`**, you will receive your verification code via the method you selected in **`code_method`**. To finish the verification process, you need to use the [**`Verify Code`**](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#verify) request.

```java
CompletableFuture<RequestVerificationCode> requestVerificationCodeAsync(
    final RequestVerificationCodeRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RequestVerificationCodeRequest`](../../doc/models/request-verification-code-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`RequestVerificationCode`](../../doc/models/request-verification-code.md)

## Example Usage

```java
RequestVerificationCodeRequest body = new RequestVerificationCodeRequest.Builder(
    "SMS",
    "en_US"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

phoneNumbersController.requestVerificationCodeAsync(body, phoneNumberID).thenAccept(result -> {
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


# Verify Code

After you received a SMS or Voice request code from [**`Request Verification Code`**](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#verify), you need to verify the code that was sent to you. To verify this code, make a **POST** request to **`{{PHONE_NUMBER_ID}}/verify_code`** that includes the code as a parameter.

#### Request Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`code`**<br/>type: Numeric String | **Required**.<br/>The code you received after calling [**`Request Verification Code`**](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#verify)(**`{{PHONE_NUMBER_ID}}/request_code`**).  |

```java
CompletableFuture<VerifyCode> verifyCodeAsync(
    final VerifyCodeRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`VerifyCodeRequest`](../../doc/models/verify-code-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`VerifyCode`](../../doc/models/verify-code.md)

## Example Usage

```java
VerifyCodeRequest body = new VerifyCodeRequest.Builder(
    "<your-requested-code>"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

phoneNumbersController.verifyCodeAsync(body, phoneNumberID).thenAccept(result -> {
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


# Set Two-Step Verification Code

You can use this endpoint to change two-step verification code associated with your account.
After you change the verification code, future requests like changing the name, must use the new code.

**You set up two-factor verification and [register a phone number](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/registration#register-phone) in the same API call.**

You must use the parameters listed below to change two-step verification

## Parameters

| Name          |  Description   |
|-------------- |--------------- |
| **`pin`**   | **Required**.<br/> A 6-digit PIN you want to use for two-step verification. |

```java
CompletableFuture<SetTwoStepVerificationCode> setTwoStepVerificationCodeAsync(
    final SetTwoStepVerificationCodeRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SetTwoStepVerificationCodeRequest`](../../doc/models/set-two-step-verification-code-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SetTwoStepVerificationCode`](../../doc/models/set-two-step-verification-code.md)

## Example Usage

```java
SetTwoStepVerificationCodeRequest body = new SetTwoStepVerificationCodeRequest.Builder(
    "<6-digit-pin>"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

phoneNumbersController.setTwoStepVerificationCodeAsync(body, phoneNumberID).thenAccept(result -> {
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

