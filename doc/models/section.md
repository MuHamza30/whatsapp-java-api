
# Section

## Structure

`Section`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Required | - | String getTitle() | setTitle(String title) |
| `Rows` | [`List<Row>`](../../doc/models/row.md) | Required | - | List<Row> getRows() | setRows(List<Row> rows) |

## Example (as JSON)

```json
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
}
```

