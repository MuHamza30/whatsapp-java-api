
# Datum 10

## Structure

`Datum10`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BusinessPublicKey` | `String` | Required | - | String getBusinessPublicKey() | setBusinessPublicKey(String businessPublicKey) |
| `BusinessPublicKeySignatureStatus` | `String` | Required | - | String getBusinessPublicKeySignatureStatus() | setBusinessPublicKeySignatureStatus(String businessPublicKeySignatureStatus) |

## Example (as JSON)

```json
{
  "business_public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqh...AQAB\n-----END PUBLIC KEY-----",
  "business_public_key_signature_status": "VALID"
}
```

