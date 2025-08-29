
# Datum 8

## Structure

`Datum8`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |
| `Categories` | `List<String>` | Required | - | List<String> getCategories() | setCategories(List<String> categories) |
| `ValidationErrors` | [`List<Datum8ValidationErrors>`](../../doc/models/containers/datum-8-validation-errors.md) | Required | This is List of a container for one-of cases. | List<Datum8ValidationErrors> getValidationErrors() | setValidationErrors(List<Datum8ValidationErrors> validationErrors) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |

## Example (as JSON)

```json
{
  "name": "my first flow",
  "status": "DRAFT",
  "categories": [
    "SIGN_UP"
  ],
  "validation_errors": [],
  "id": "flow-1"
}
```

