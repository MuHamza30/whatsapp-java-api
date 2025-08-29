
# Register Phone Number Request

## Structure

`RegisterPhoneNumberRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `Pin` | `String` | Required | - | String getPin() | setPin(String pin) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "pin": "6-digit-pin"
}
```

