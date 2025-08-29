
# Button

## Structure

`Button`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Reply` | [`Reply`](../../doc/models/reply.md) | Required | - | Reply getReply() | setReply(Reply reply) |

## Example (as JSON)

```json
{
  "type": "reply",
  "reply": {
    "id": "<UNIQUE_BUTTON_ID_1>",
    "title": "<BUTTON_TITLE_1>"
  }
}
```

