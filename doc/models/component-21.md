
# Component 21

## Structure

`Component21`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Parameters` | [`List<Parameters10>`](../../doc/models/parameters-10.md) | Required | - | List<Parameters10> getParameters() | setParameters(List<Parameters10> parameters) |
| `SubType` | `String` | Optional | - | String getSubType() | setSubType(String subType) |
| `Index` | `Integer` | Optional | - | Integer getIndex() | setIndex(Integer index) |

## Example (as JSON)

```json
{
  "type": "body",
  "parameters": [
    {
      "type": "text",
      "text": "*Mr. Jones*"
    }
  ],
  "sub_type": "sub_type4",
  "index": 0
}
```

