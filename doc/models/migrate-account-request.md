
# Migrate Account Request

## Structure

`MigrateAccountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `Pin` | `String` | Required | - | String getPin() | setPin(String pin) |
| `Backup` | [`Backup`](../../doc/models/backup.md) | Required | - | Backup getBackup() | setBackup(Backup backup) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "pin": "6-digit-pin",
  "backup": {
    "data": "backup_data",
    "password": "password"
  }
}
```

