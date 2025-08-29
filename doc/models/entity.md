
# Entity

## Structure

`Entity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EntityType` | `String` | Required | - | String getEntityType() | setEntityType(String entityType) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `CanSendMessage` | `String` | Required | - | String getCanSendMessage() | setCanSendMessage(String canSendMessage) |
| `Errors` | [`List<Error>`](../../doc/models/error.md) | Optional | - | List<Error> getErrors() | setErrors(List<Error> errors) |

## Example (as JSON)

```json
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
    },
    {
      "error_code": 214,
      "error_description": "error_description2",
      "possible_solution": "possible_solution2"
    }
  ]
}
```

