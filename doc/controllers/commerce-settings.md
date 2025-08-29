# Commerce Settings

```java
CommerceSettingsController commerceSettingsController = client.getCommerceSettingsController();
```

## Class Name

`CommerceSettingsController`

## Methods

* [Get Commerce Settings](../../doc/controllers/commerce-settings.md#get-commerce-settings)
* [Set or Update Commerce Settings](../../doc/controllers/commerce-settings.md#set-or-update-commerce-settings)


# Get Commerce Settings

- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services) (Cloud API)
- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/on-premises/guides/commerce-guides) (On-Premises API)
- Endpoint reference: [WhatsApp Business Phone Number > WhatsApp Commerce Settings](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/whatsapp_commerce_settings)

```java
CompletableFuture<ExampleResponse19> getCommerceSettingsAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse19`](../../doc/models/example-response-19.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

commerceSettingsController.getCommerceSettingsAsync(phoneNumberID).thenAccept(result -> {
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
      "is_cart_enabled": true,
      "is_catalog_visible": true,
      "id": "527759822865714"
    }
  ]
}
```


# Set or Update Commerce Settings

- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services) (Cloud API)
- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/on-premises/guides/commerce-guides) (On-Premises API)
- Endpoint reference: [WhatsApp Business Phone Number > WhatsApp Commerce Settings](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/whatsapp_commerce_settings)

```java
CompletableFuture<ExampleResponse16> setOrUpdateCommerceSettingsAsync(
    final boolean isCartEnabled,
    final boolean isCatalogVisible,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isCartEnabled` | `boolean` | Query, Required | - |
| `isCatalogVisible` | `boolean` | Query, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse16`](../../doc/models/example-response-16.md)

## Example Usage

```java
boolean isCartEnabled = true;
boolean isCatalogVisible = true;
String phoneNumberID = "Phone-Number-ID6";

commerceSettingsController.setOrUpdateCommerceSettingsAsync(isCartEnabled, isCatalogVisible, phoneNumberID).thenAccept(result -> {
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

