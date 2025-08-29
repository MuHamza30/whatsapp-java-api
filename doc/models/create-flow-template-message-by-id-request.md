
# Create Flow Template Message by ID Request

## Structure

`CreateFlowTemplateMessageByIDRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Components` | [`List<Component18>`](../../doc/models/component-18.md) | Required | - | List<Component18> getComponents() | setComponents(List<Component18> components) |

## Example (as JSON)

```json
{
  "name": "<TEMPLATE_NAME>",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
    {
      "type": "body",
      "text": "Check out this new offer",
      "buttons": [
        {
          "type": "type2",
          "text": "text2",
          "flow_id": "flow_id2",
          "navigate_screen": "navigate_screen8",
          "flow_action": "flow_action2"
        },
        {
          "type": "type2",
          "text": "text2",
          "flow_id": "flow_id2",
          "navigate_screen": "navigate_screen8",
          "flow_action": "flow_action2"
        }
      ]
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "FLOW",
          "text": "Check out this offer!",
          "flow_id": "{{Flow-ID}}",
          "navigate_screen": "<SCREEN_ID>",
          "flow_action": "navigate"
        }
      ],
      "text": "text4"
    }
  ]
}
```

