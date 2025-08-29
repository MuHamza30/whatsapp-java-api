
# Migrate Flows

## Structure

`MigrateFlows`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MigratedFlows` | [`List<MigratedFlow>`](../../doc/models/migrated-flow.md) | Required | - | List<MigratedFlow> getMigratedFlows() | setMigratedFlows(List<MigratedFlow> migratedFlows) |
| `FailedFlows` | [`List<FailedFlow>`](../../doc/models/failed-flow.md) | Required | - | List<FailedFlow> getFailedFlows() | setFailedFlows(List<FailedFlow> failedFlows) |

## Example (as JSON)

```json
{
  "migrated_flows": [
    {
      "source_id": "source-flow-1",
      "source_name": "appointment",
      "migrated_id": "dest-flow-1"
    }
  ],
  "failed_flows": [
    {
      "source_name": "leadgen",
      "error_code": "4233041",
      "error_message": "Flows Migration Error: Flow name not found in source WABA."
    }
  ]
}
```

