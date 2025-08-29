
# Button 5

## Structure

`Button5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `OtpType` | `String` | Required | - | String getOtpType() | setOtpType(String otpType) |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `AutofillText` | `String` | Required | - | String getAutofillText() | setAutofillText(String autofillText) |
| `PackageName` | `String` | Required | - | String getPackageName() | setPackageName(String packageName) |
| `SignatureHash` | `String` | Required | - | String getSignatureHash() | setSignatureHash(String signatureHash) |

## Example (as JSON)

```json
{
  "type": "OTP",
  "otp_type": "ONE_TAP",
  "text": "Copy Code",
  "autofill_text": "Autofill",
  "package_name": "com.example.luckyshrub",
  "signature_hash": "K8a%2FAINcGX7"
}
```

