
# Component 19

## Structure

`Component19`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `SubType` | `String` | Required | - | String getSubType() | setSubType(String subType) |
| `Index` | `String` | Required | - | String getIndex() | setIndex(String index) |
| `Parameters` | [`List<Parameters6>`](../../doc/models/parameters-6.md) | Required | - | List<Parameters6> getParameters() | setParameters(List<Parameters6> parameters) |

## Example (as JSON)

```json
{
  "type": "button",
  "sub_type": "flow",
  "index": "0",
  "parameters": [
    {
      "type": "action",
      "action": {
        "flow_token": "<FLOW_TOKEN>",
        "flow_action_data": {
          "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
        }
      }
    }
  ]
}
```

