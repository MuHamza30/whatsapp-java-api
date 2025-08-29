
# Create Flow Template Message by Flow JSON Request

## Structure

`CreateFlowTemplateMessageByFlowJSONRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Components` | [`List<Component17>`](../../doc/models/component-17.md) | Required | - | List<Component17> getComponents() | setComponents(List<Component17> components) |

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
          "flow_json": "flow_json6",
          "navigate_screen": "navigate_screen8",
          "flow_action": "flow_action2"
        },
        {
          "type": "type2",
          "text": "text2",
          "flow_json": "flow_json6",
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
          "flow_json": "{\"version\":\"5.0\",\"screens\":[{\"id\":\"WELCOME_SCREEN\",\"layout\":{\"type\":\"SingleColumnLayout\",\"children\":[{\"type\":\"TextHeading\",\"text\":\"Hello World\"},{\"type\":\"Footer\",\"label\":\"Complete\",\"on-click-action\":{\"name\":\"complete\",\"payload\":{}}}]},\"title\":\"Welcome\",\"terminal\":true,\"success\":true,\"data\":{}}]}",
          "navigate_screen": "WELCOME_SCREEN",
          "flow_action": "navigate"
        }
      ],
      "text": "text4"
    }
  ]
}
```

