
# Template 5

## Structure

`Template5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `Components` | [`List<Component19>`](../../doc/models/component-19.md) | Required | - | List<Component19> getComponents() | setComponents(List<Component19> components) |

## Example (as JSON)

```json
{
  "name": "<TEMPLATE_NAME>",
  "language": {
    "code": "en_US"
  },
  "components": [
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
  ]
}
```

