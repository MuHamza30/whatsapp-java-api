
# Block User S Request

## Structure

`BlockUserSRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `BlockUsers` | [`List<BlockUser>`](../../doc/models/block-user.md) | Required | - | List<BlockUser> getBlockUsers() | setBlockUsers(List<BlockUser> blockUsers) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "block_users": [
    {
      "user": "{{Recipient-Phone-Number}}"
    }
  ]
}
```

