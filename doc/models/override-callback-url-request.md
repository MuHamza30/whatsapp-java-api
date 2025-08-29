
# Override Callback URL Request

## Structure

`OverrideCallbackURLRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OverrideCallbackUri` | `String` | Required | - | String getOverrideCallbackUri() | setOverrideCallbackUri(String overrideCallbackUri) |
| `VerifyToken` | `String` | Required | - | String getVerifyToken() | setVerifyToken(String verifyToken) |

## Example (as JSON)

```json
{
  "override_callback_uri": "<ALTERNATE_WEBHOOK_ENDPOINT_URL>",
  "verify_token": "<ALTERNATE_WEBOOK_ENDPOINT_VERIFICATION_TOKEN>"
}
```

