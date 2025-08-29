
# List Assets

## Structure

`ListAssets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Datum9>`](../../doc/models/datum-9.md) | Required | - | List<Datum9> getData() | setData(List<Datum9> data) |
| `Paging` | [`Paging`](../../doc/models/paging.md) | Required | - | Paging getPaging() | setPaging(Paging paging) |

## Example (as JSON)

```json
{
  "data": [
    {
      "name": "flow.json",
      "asset_type": "FLOW_JSON",
      "download_url": "https://scontent.xx.fbcdn.net/m1/v/t0.57323-24/An_Hq0jnfJ..."
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIU...",
      "after": "QVFIU..."
    }
  }
}
```

