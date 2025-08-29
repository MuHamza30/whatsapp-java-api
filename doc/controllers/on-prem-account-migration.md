# On Prem Account Migration

```java
OnPremAccountMigrationController onPremAccountMigrationController = client.getOnPremAccountMigrationController();
```

## Class Name

`OnPremAccountMigrationController`


# Migrate Account

To migrate your account, make a **POST** call to the **`/{{Phone-Number-ID}}/register`** endpoint and include the parameters listed below.

Your request may take as long as 15 seconds to finish. During this period, your on-premise deployment is automatically disconnected from WhatsApp server and shutdown; the business account will start up in the cloud-hosted service at the same time. After the request finishes successfully, you can send messages immediately.

## Request Parameters

| Name                  | Description               |
|-----------------------|---------------------------|
|**`messaging_product`**| **Required**.<br/>Messaging service used for the request. For account migration, always use `"whatsapp"`.
| **`pin`**             |**Required**.<br/>A 6-digit pin you have previously set up — See [Set Two-Step Verification](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/two-step-verification) If you use the wrong pin, your on-premise deployment will be down and will be disconnected from the WhatsApp servers.<br/>If you haven't set up or you have disabled two-step verification, provide a random 6-digit pin in the request, and this will be used to enable two-step verification in the WhatsApp Business Cloud-Based API. |
|**`backup.data`** | **Required**.<br/>The data value you get when you backup your on-premise deployment. This contains the account registration info and application settings. <br/>For more information, see [Backup and Restore](https://developers.facebook.com/docs/whatsapp/api/settings/backup-and-restore) to backup your on-premise implementation. |
|**`backup.password`** | **Required**.<br/>The password you used in the backup API of your On-Premise deployment.|

```java
CompletableFuture<MigrateAccount> migrateAccountAsync(
    final MigrateAccountRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`MigrateAccountRequest`](../../doc/models/migrate-account-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`MigrateAccount`](../../doc/models/migrate-account.md)

## Example Usage

```java
MigrateAccountRequest body = new MigrateAccountRequest.Builder(
    "whatsapp",
    "6-digit-pin",
    new Backup.Builder(
        "backup_data",
        "password"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

onPremAccountMigrationController.migrateAccountAsync(body, phoneNumberID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "success": "true"
}
```

