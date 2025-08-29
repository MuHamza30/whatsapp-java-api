
# Data 10

## Structure

`Data10`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BusinessProfile` | [`BusinessProfile1`](../../doc/models/business-profile-1.md) | Required | - | BusinessProfile1 getBusinessProfile() | setBusinessProfile(BusinessProfile1 businessProfile) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |

## Example (as JSON)

```json
{
  "business_profile": {
    "messaging_product": "whatsapp",
    "address": "<business-address>",
    "description": "<business-description>",
    "vertical": "<business-industry>",
    "about": "<profile-about-text>",
    "email": "<business-email>",
    "websites": [
      "https://website-1",
      "https://website-2"
    ],
    "profile_picture_url": "https://pps.whatsapp.net/...",
    "id": "<business-profile-id>"
  },
  "id": "<phone-number-id>"
}
```

