
# Interactive

## Structure

`Interactive`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Header` | [`Header`](../../doc/models/header.md) | Required | - | Header getHeader() | setHeader(Header header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action`](../../doc/models/action.md) | Required | - | Action getAction() | setAction(Action action) |

## Example (as JSON)

```json
{
  "type": "list",
  "header": {
    "type": "text",
    "text": "<HEADER_TEXT>"
  },
  "body": {
    "text": "<BODY_TEXT>"
  },
  "footer": {
    "text": "<FOOTER_TEXT>"
  },
  "action": {
    "button": "<BUTTON_TEXT>",
    "sections": [
      {
        "title": "<LIST_SECTION_1_TITLE>",
        "rows": [
          {
            "id": "<LIST_SECTION_1_ROW_1_ID>",
            "title": "<SECTION_1_ROW_1_TITLE>",
            "description": "<SECTION_1_ROW_1_DESC>"
          },
          {
            "id": "<LIST_SECTION_1_ROW_2_ID>",
            "title": "<SECTION_1_ROW_2_TITLE>",
            "description": "<SECTION_1_ROW_2_DESC>"
          }
        ]
      },
      {
        "title": "<LIST_SECTION_2_TITLE>",
        "rows": [
          {
            "id": "<LIST_SECTION_2_ROW_1_ID>",
            "title": "<SECTION_2_ROW_1_TITLE>",
            "description": "<SECTION_2_ROW_1_DESC>"
          },
          {
            "id": "<LIST_SECTION_2_ROW_2_ID>",
            "title": "<SECTION_2_ROW_2_TITLE>",
            "description": "<SECTION_2_ROW_2_DESC>"
          }
        ]
      }
    ]
  }
}
```

