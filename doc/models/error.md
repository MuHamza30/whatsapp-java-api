
# Error

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ErrorCode` | `int` | Required | - | int getErrorCode() | setErrorCode(int errorCode) |
| `ErrorDescription` | `String` | Required | - | String getErrorDescription() | setErrorDescription(String errorDescription) |
| `PossibleSolution` | `String` | Required | - | String getPossibleSolution() | setPossibleSolution(String possibleSolution) |

## Example (as JSON)

```json
{
  "error_code": 141006,
  "error_description": "There is an error with the payment method. This will block business initiated conversations.",
  "possible_solution": "There was an error with your payment method. Please add a new payment method to the account."
}
```

