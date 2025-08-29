
# Get Encryption Public Key

## Structure

`GetEncryptionPublicKey`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Datum10>`](../../doc/models/datum-10.md) | Required | - | List<Datum10> getData() | setData(List<Datum10> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "business_public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqh...AQAB\n-----END PUBLIC KEY-----",
      "business_public_key_signature_status": "VALID"
    }
  ]
}
```

