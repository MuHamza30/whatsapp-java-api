
# Template 7

## Structure

`Template7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | [`Language7`](../../doc/models/language-7.md) | Required | - | Language7 getLanguage() | setLanguage(Language7 language) |
| `Components` | [`List<Component20>`](../../doc/models/component-20.md) | Required | - | List<Component20> getComponents() | setComponents(List<Component20> components) |

## Example (as JSON)

```json
{
  "name": "sample_shipping_confirmation",
  "language": {
    "code": "en_US",
    "policy": "deterministic"
  },
  "components": [
    {
      "type": "body",
      "parameters": [
        {
          "type": "text",
          "text": "2"
        }
      ]
    }
  ]
}
```

