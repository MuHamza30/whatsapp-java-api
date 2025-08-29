# Business Compliance

```java
BusinessComplianceController businessComplianceController = client.getBusinessComplianceController();
```

## Class Name

`BusinessComplianceController`

## Methods

* [Get India-Based Business Compliance Info](../../doc/controllers/business-compliance.md#get-india-based-business-compliance-info)
* [Add India-Based Business Compliance Info](../../doc/controllers/business-compliance.md#add-india-based-business-compliance-info)


# Get India-Based Business Compliance Info

```java
CompletableFuture<SampleResponse> getIndiaBasedBusinessComplianceInfoAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SampleResponse`](../../doc/models/sample-response.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

businessComplianceController.getIndiaBasedBusinessComplianceInfoAsync(phoneNumberID).thenAccept(result -> {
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
      "entity_name": "Lucky Shrub",
      "entity_type": "Partnership",
      "is_registered": true,
      "grievance_officer_details": {
        "name": "Chandravati P.",
        "email": "chandravati@luckyshrub.com",
        "landline_number": "+913857614343",
        "mobile_number": "+913854559033"
      },
      "customer_care_details": {
        "email": "support@luckyshrub.com",
        "landline_number": "+913857614343",
        "mobile_number": "+913854559033"
      },
      "messaging_product": "whatsapp"
    }
  ]
}
```


# Add India-Based Business Compliance Info

```java
CompletableFuture<SampleResponse1> addIndiaBasedBusinessComplianceInfoAsync(
    final String body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `String` | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SampleResponse1`](../../doc/models/sample-response-1.md)

## Example Usage

```java
String body = "{\n    \"messaging_product\": \"whatsapp\",\n    \"entity_name\": \"<ENTITY_NAME>\",\n    \"entity_type\": \"<ENTITY_TYPE>\",\n    \"is_registered\": <IS_REGISTERED>,\n    \"grievance_officer_details\": {\n        \"name\": \"<GRIEVANCE_OFFER_NAME>\",\n        \"email\": \"<GRIEVANCE_OFFER_EMAIL>\",\n        \"landline_number\": \"<GRIEVANCE_OFFER_LANDLINE_NUMBER>\",\n        \"mobile_number\": \"<GRIEVANCE_OFFER_MOBILE_NUMBER>\"\n    },\n    \"customer_care_details\": {\n        \"email\": \"<CUSTOMER_CARE_EMAIL>\",\n        \"landline_number\": \"<CUSTOMER_CARE_LANDLINE_NUMBER>\",\n        \"mobile_number\": \"<CUSTOMER_CARE_MOBILE_NUMBER>\"\n    }\n}";
String phoneNumberID = "Phone-Number-ID6";

businessComplianceController.addIndiaBasedBusinessComplianceInfoAsync(body, phoneNumberID).thenAccept(result -> {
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

