
# Button 9

## Structure

`Button9`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `PhoneNumber` | `String` | Optional | - | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `Url` | `String` | Optional | - | String getUrl() | setUrl(String url) |
| `Example` | `List<String>` | Optional | - | List<String> getExample() | setExample(List<String> example) |

## Example (as JSON)

```json
{
  "type": "PHONE_NUMBER",
  "text": "Call",
  "phone_number": "15550051310",
  "url": "url6",
  "example": [
    "example8",
    "example9",
    "example0"
  ]
}
```

