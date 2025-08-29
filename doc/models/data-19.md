
# Data 19

## Structure

`Data19`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EntityName` | `String` | Required | - | String getEntityName() | setEntityName(String entityName) |
| `EntityType` | `String` | Required | - | String getEntityType() | setEntityType(String entityType) |
| `IsRegistered` | `boolean` | Required | - | boolean getIsRegistered() | setIsRegistered(boolean isRegistered) |
| `GrievanceOfficerDetails` | [`GrievanceOfficerDetails`](../../doc/models/grievance-officer-details.md) | Required | - | GrievanceOfficerDetails getGrievanceOfficerDetails() | setGrievanceOfficerDetails(GrievanceOfficerDetails grievanceOfficerDetails) |
| `CustomerCareDetails` | [`CustomerCareDetails`](../../doc/models/customer-care-details.md) | Required | - | CustomerCareDetails getCustomerCareDetails() | setCustomerCareDetails(CustomerCareDetails customerCareDetails) |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |

## Example (as JSON)

```json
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
```

