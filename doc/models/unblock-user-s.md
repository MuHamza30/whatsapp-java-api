
# Unblock User S

## Structure

`UnblockUserS`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `BlockUsers` | [`BlockUsers3`](../../doc/models/block-users-3.md) | Required | - | BlockUsers3 getBlockUsers() | setBlockUsers(BlockUsers3 blockUsers) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "block_users": {
    "removed_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```

