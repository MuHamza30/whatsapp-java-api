
# Template 8

## Structure

`Template8`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | [`Language7`](../../doc/models/language-7.md) | Required | - | Language7 getLanguage() | setLanguage(Language7 language) |
| `Components` | [`List<Component21>`](../../doc/models/component-21.md) | Required | - | List<Component21> getComponents() | setComponents(List<Component21> components) |

## Example (as JSON)

```json
{
  "name": "sample_issue_resolution",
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
          "text": "*Mr. Jones*"
        }
      ],
      "sub_type": "sub_type8",
      "index": 158
    },
    {
      "type": "button",
      "sub_type": "quick_reply",
      "index": 0,
      "parameters": [
        {
          "type": "text",
          "text": "Yes"
        }
      ]
    },
    {
      "type": "button",
      "sub_type": "quick_reply",
      "index": 1,
      "parameters": [
        {
          "type": "text",
          "text": "No"
        }
      ]
    }
  ]
}
```

