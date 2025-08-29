
# Upload Audio Request

## Structure

`UploadAudioRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `File` | `String` | Required | - | String getFile() | setFile(String file) |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |

## Example (as JSON)

```json
{
  "file": "@/local/path/file.ogg;type=audio/ogg",
  "messaging_product": "whatsapp"
}
```

