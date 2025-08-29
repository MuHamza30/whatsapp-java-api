
# Parameters 6

## Structure

`Parameters6`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Action` | [`Action11`](../../doc/models/action-11.md) | Required | - | Action11 getAction() | setAction(Action11 action) |

## Example (as JSON)

```json
{
  "type": "action",
  "action": {
    "flow_token": "<FLOW_TOKEN>",
    "flow_action_data": {
      "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
    }
  }
}
```

