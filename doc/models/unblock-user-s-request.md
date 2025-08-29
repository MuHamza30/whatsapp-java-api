
# Unblock User S Request

## Structure

`UnblockUserSRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `BlockUsers` | [`List<BlockUsers2>`](../../doc/models/block-users-2.md) | Required | - | List<BlockUsers2> getBlockUsers() | setBlockUsers(List<BlockUsers2> blockUsers) |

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

