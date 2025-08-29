# Setup Endpoint Encryption

```java
SetupEndpointEncryptionController setupEndpointEncryptionController = client.getSetupEndpointEncryptionController();
```

## Class Name

`SetupEndpointEncryptionController`

## Methods

* [Set Encryption Public Key](../../doc/controllers/setup-endpoint-encryption.md#set-encryption-public-key)
* [Get Encryption Public Key](../../doc/controllers/setup-endpoint-encryption.md#get-encryption-public-key)


# Set Encryption Public Key

Sets the public key that is used for encrypting the data channel requests

```java
CompletableFuture<SetEncryptionPublicKey> setEncryptionPublicKeyAsync(
    final String businessPublicKey,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessPublicKey` | `String` | Form, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SetEncryptionPublicKey`](../../doc/models/set-encryption-public-key.md)

## Example Usage

```java
String businessPublicKey = "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKC\n...\n8QIDAQAB\n-----END PUBLIC KEY-----";
String phoneNumberID = "Phone-Number-ID6";

setupEndpointEncryptionController.setEncryptionPublicKeyAsync(businessPublicKey, phoneNumberID).thenAccept(result -> {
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


# Get Encryption Public Key

```java
CompletableFuture<GetEncryptionPublicKey> getEncryptionPublicKeyAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`GetEncryptionPublicKey`](../../doc/models/get-encryption-public-key.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

setupEndpointEncryptionController.getEncryptionPublicKeyAsync(phoneNumberID).thenAccept(result -> {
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
      "business_public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqh...AQAB\n-----END PUBLIC KEY-----",
      "business_public_key_signature_status": "VALID"
    }
  ]
}
```

