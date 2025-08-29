
# Block User S

## Structure

`BlockUserS`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `BlockUsers` | [`BlockUsers1`](../../doc/models/block-users-1.md) | Required | - | BlockUsers1 getBlockUsers() | setBlockUsers(BlockUsers1 blockUsers) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "block_users": {
    "added_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```

