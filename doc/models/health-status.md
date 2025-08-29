
# Health Status

## Structure

`HealthStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CanSendMessage` | `String` | Required | - | String getCanSendMessage() | setCanSendMessage(String canSendMessage) |
| `Entities` | [`List<Entity>`](../../doc/models/entity.md) | Required | - | List<Entity> getEntities() | setEntities(List<Entity> entities) |

## Example (as JSON)

```json
{
  "can_send_message": "BLOCKED",
  "entities": [
    {
      "entity_type": "FLOW",
      "id": "flow-1",
      "can_send_message": "AVAILABLE",
      "errors": [
        {
          "error_code": 214,
          "error_description": "error_description2",
          "possible_solution": "possible_solution2"
        },
        {
          "error_code": 214,
          "error_description": "error_description2",
          "possible_solution": "possible_solution2"
        }
      ]
    },
    {
      "entity_type": "WABA",
      "id": "waba-1",
      "can_send_message": "BLOCKED",
      "errors": [
        {
          "error_code": 141006,
          "error_description": "There is an error with the payment method. This will block business initiated conversations.",
          "possible_solution": "There was an error with your payment method. Please add a new payment method to the account."
        },
        {
          "error_code": 141014,
          "error_description": "The WABA is banned.",
          "possible_solution": "Please visit Business Support Home for more details (https://business.facebook.com/accountquality) on how to appeal the ban."
        }
      ]
    },
    {
      "entity_type": "BUSINESS",
      "id": "business-1",
      "can_send_message": "LIMITED",
      "errors": [
        {
          "error_code": 141010,
          "error_description": "The Business has not passed business verification.",
          "possible_solution": "Visit business settings and start or resolve the business verification request."
        }
      ]
    },
    {
      "entity_type": "APP",
      "id": "app-1",
      "can_send_message": "AVAILABLE",
      "errors": [
        {
          "error_code": 214,
          "error_description": "error_description2",
          "possible_solution": "possible_solution2"
        },
        {
          "error_code": 214,
          "error_description": "error_description2",
          "possible_solution": "possible_solution2"
        }
      ]
    }
  ]
}
```

