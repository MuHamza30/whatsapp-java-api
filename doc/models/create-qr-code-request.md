
# Create QR Code Request

## Structure

`CreateQRCodeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PrefilledMessage` | `String` | Required | - | String getPrefilledMessage() | setPrefilledMessage(String prefilledMessage) |
| `GenerateQrImage` | `String` | Required | - | String getGenerateQrImage() | setGenerateQrImage(String generateQrImage) |

## Example (as JSON)

```json
{
  "prefilled_message": "<PREFILLED_MESSAGE>",
  "generate_qr_image": "<GENERATE_QR_IMAGE>"
}
```

