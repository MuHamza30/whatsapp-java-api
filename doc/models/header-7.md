
# Header 7

## Structure

`Header7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Image` | [`Image6`](../../doc/models/image-6.md) | Required | - | Image6 getImage() | setImage(Image6 image) |

## Example (as JSON)

```json
{
  "type": "image",
  "image": {
    "link": "http(s)://the-url",
    "provider": {
      "name": "provider-name"
    }
  }
}
```

