
# Flow Action Payload

## Structure

`FlowActionPayload`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Screen` | `String` | Required | - | String getScreen() | setScreen(String screen) |
| `Data` | [`Data`](../../doc/models/data.md) | Required | - | Data getData() | setData(Data data) |

## Example (as JSON)

```json
{
  "screen": "<SCREEN_ID>",
  "data": {
    "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
  }
}
```

