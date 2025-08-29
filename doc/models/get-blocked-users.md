
# Get Blocked Users

## Structure

`GetBlockedUsers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Data18>`](../../doc/models/data-18.md) | Required | - | List<Data18> getData() | setData(List<Data18> data) |
| `Paging` | [`Paging`](../../doc/models/paging.md) | Required | - | Paging getPaging() | setPaging(Paging paging) |

## Example (as JSON)

```json
{
  "data": [
    {
      "messaging_product": "whatsapp",
      "wa_id": "16505551234"
    }
  ],
  "paging": {
    "cursors": {
      "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD",
      "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD"
    }
  }
}
```

