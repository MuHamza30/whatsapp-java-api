# Block Users

```java
BlockUsersController blockUsersController = client.getBlockUsersController();
```

## Class Name

`BlockUsersController`

## Methods

* [Get Blocked Users](../../doc/controllers/block-users.md#get-blocked-users)
* [Block User S](../../doc/controllers/block-users.md#block-user-s)
* [Unblock User S](../../doc/controllers/block-users.md#unblock-user-s)


# Get Blocked Users

- Guide: [Block Users](https://developers.facebook.com/docs/whatsapp/cloud-api/block-users)

- Endpoint reference: [GET WhatsApp Buiness Phone Number &gt; block_users](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/block_users/#Reading)

```java
CompletableFuture<GetBlockedUsers> getBlockedUsersAsync(
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`GetBlockedUsers`](../../doc/models/get-blocked-users.md)

## Example Usage

```java
String phoneNumberID = "Phone-Number-ID6";

blockUsersController.getBlockedUsersAsync(phoneNumberID).thenAccept(result -> {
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
  "data": [
    {
      "messaging_product": "whatsapp",
      "wa_id": "16505551234"
    }
  ],
  "paging": {
    "cursors": {
      "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD",
      "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD"
    }
  }
}
```


# Block User S

- Guide: [Block Users](https://developers.facebook.com/docs/whatsapp/cloud-api/block-users)

- Endpoint reference: [POST WhatsApp Buiness Phone Number &gt; block_users](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/block_users/#Creating)

```java
CompletableFuture<BlockUserS> blockUserSAsync(
    final BlockUserSRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BlockUserSRequest`](../../doc/models/block-user-s-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`BlockUserS`](../../doc/models/block-user-s.md)

## Example Usage

```java
BlockUserSRequest body = new BlockUserSRequest.Builder(
    "whatsapp",
    Arrays.asList(
        new BlockUser.Builder(
            "{{Recipient-Phone-Number}}"
        )
        .build()
    )
)
.build();

String phoneNumberID = "Phone-Number-ID6";

blockUsersController.blockUserSAsync(body, phoneNumberID).thenAccept(result -> {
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
  "messaging_product": "whatsapp",
  "block_users": {
    "added_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```


# Unblock User S

- Guide: [Block Users](https://developers.facebook.com/docs/whatsapp/cloud-api/block-users)

- Endpoint reference: [DELETE WhatsApp Buiness Phone Number &gt; block_users](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/block_users/#Deleting)

```java
CompletableFuture<UnblockUserS> unblockUserSAsync(
    final UnblockUserSRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UnblockUserSRequest`](../../doc/models/unblock-user-s-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`UnblockUserS`](../../doc/models/unblock-user-s.md)

## Example Usage

```java
UnblockUserSRequest body = new UnblockUserSRequest.Builder(
    "whatsapp",
    Arrays.asList(
        new BlockUsers2.Builder(
            "{{Recipient-Phone-Number}}"
        )
        .build()
    )
)
.build();

String phoneNumberID = "Phone-Number-ID6";

blockUsersController.unblockUserSAsync(body, phoneNumberID).thenAccept(result -> {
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
  "messaging_product": "whatsapp",
  "block_users": {
    "removed_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```

