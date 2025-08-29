
# Update Business Profile Request

## Structure

`UpdateBusinessProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `Address` | `String` | Required | - | String getAddress() | setAddress(String address) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `Vertical` | `String` | Required | - | String getVertical() | setVertical(String vertical) |
| `About` | `String` | Required | - | String getAbout() | setAbout(String about) |
| `Email` | `String` | Required | - | String getEmail() | setEmail(String email) |
| `Websites` | `List<String>` | Required | - | List<String> getWebsites() | setWebsites(List<String> websites) |
| `ProfilePictureHandle` | `String` | Required | - | String getProfilePictureHandle() | setProfilePictureHandle(String profilePictureHandle) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "address": "<business-address>",
  "description": "<business-description>",
  "vertical": "<business-industry>",
  "about": "<profile-about-text>",
  "email": "<business-email>",
  "websites": [
    "<https://website-1>",
    "<https://website-2>"
  ],
  "profile_picture_handle": "<IMAGE_HANDLE_ID>"
}
```

