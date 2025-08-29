# Update Flow

```java
UpdateFlowController updateFlowController = client.getUpdateFlowController();
```

## Class Name

`UpdateFlowController`

## Methods

* [Update Flow JSON](../../doc/controllers/update-flow.md#update-flow-json)
* [Publish Flow](../../doc/controllers/update-flow.md#publish-flow)
* [Update Flow Metadata](../../doc/controllers/update-flow.md#update-flow-metadata)
* [List Assets Get Flow JSON URL](../../doc/controllers/update-flow.md#list-assets-get-flow-json-url)
* [Deprecate Flow](../../doc/controllers/update-flow.md#deprecate-flow)
* [Delete Flow](../../doc/controllers/update-flow.md#delete-flow)


# Update Flow JSON

Used to upload a flow JSON file with the flow content. Refer to flow JSON documentation here [https://developers.facebook.com/docs/whatsapp/flows/reference/flowjson](https://developers.facebook.com/docs/whatsapp/flows/reference/flowjson)

The file must be attached as from data. The response will include any validation errors in the JSON file

```java
CompletableFuture<UploadFlowJSONAsset> updateFlowJSONAsync(
    final FileWrapper file,
    final String name,
    final String assetType,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileWrapper` | Form, Required | - |
| `name` | `String` | Form, Required | - |
| `assetType` | `String` | Form, Required | - |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`UploadFlowJSONAsset`](../../doc/models/upload-flow-json-asset.md)

## Example Usage

```java
FileWrapper file = new FileWrapper(new File("dummy_file"), "optional-content-type");
String name = "flow.json";
String assetType = "FLOW_JSON";
String flowID = "Flow-ID4";

updateFlowController.updateFlowJSONAsync(file, name, assetType, flowID).thenAccept(result -> {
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
  "success": true,
  "validation_errors": [
    {
      "error": "INVALID_PROPERTY",
      "error_type": "JSON_SCHEMA_ERROR",
      "message": "The property \"initial-text\" cannot be specified at \"$root/screens/0/layout/children/2/children/0\".",
      "line_start": 46,
      "line_end": 46,
      "column_start": 17,
      "column_end": 30
    }
  ]
}
```


# Publish Flow

Updates the status of the flow as "PUBLISHED". This action is not reversible. The flow and its assets become immutable once published. To update the flow, you must create a new flow and specify the previous flow id as the \`clone_flow_id\` parameter

```java
CompletableFuture<PublishFlow> publishFlowAsync(
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`PublishFlow`](../../doc/models/publish-flow.md)

## Example Usage

```java
String flowID = "Flow-ID4";

updateFlowController.publishFlowAsync(flowID).thenAccept(result -> {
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
  "success": true
}
```


# Update Flow Metadata

```java
CompletableFuture<UpdateFlowMetadata> updateFlowMetadataAsync(
    final String name,
    final List<String> categories,
    final String endpointUri,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Form, Required | - |
| `categories` | `List<String>` | Form, Required | A list of Flow categories. Multiple values are possible, but at least one is required. Choose the values which represent your business use case.<br><br>Allowed values: "SIGN_UP", "SIGN_IN", "APPOINTMENT_BOOKING", "LEAD_GENERATION", "CONTACT_US", "CUSTOMER_SUPPORT", "SURVEY", "OTHER" |
| `endpointUri` | `String` | Form, Required | Endpoint URI for the Flow |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`UpdateFlowMetadata`](../../doc/models/update-flow-metadata.md)

## Example Usage

```java
String name = "<NEW_FLOW_NAME>";
List<String> categories = Arrays.asList(
    "OTHER"
);

String endpointUri = "https://example.com";
String flowID = "Flow-ID4";

updateFlowController.updateFlowMetadataAsync(name, categories, endpointUri, flowID).thenAccept(result -> {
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
  "success": true
}
```


# List Assets Get Flow JSON URL

Returns all assets attached to the flow. Currently only FLOW_JSON asset is supported

```java
CompletableFuture<ListAssets> listAssetsGetFlowJSONURLAsync(
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`ListAssets`](../../doc/models/list-assets.md)

## Example Usage

```java
String flowID = "Flow-ID4";

updateFlowController.listAssetsGetFlowJSONURLAsync(flowID).thenAccept(result -> {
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
      "name": "flow.json",
      "asset_type": "FLOW_JSON",
      "download_url": "https://scontent.xx.fbcdn.net/m1/v/t0.57323-24/An_Hq0jnfJ..."
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIU...",
      "after": "QVFIU..."
    }
  }
}
```


# Deprecate Flow

Updates the status of the flow as "DEPRECATED". This action is not reversible. Only a published flow can be deprecated to prevent sending or opening it.

```java
CompletableFuture<DeprecateFlow> deprecateFlowAsync(
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`DeprecateFlow`](../../doc/models/deprecate-flow.md)

## Example Usage

```java
String flowID = "Flow-ID4";

updateFlowController.deprecateFlowAsync(flowID).thenAccept(result -> {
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
  "success": true
}
```


# Delete Flow

Deletes the flow entirely. This action is not reversible. Only a DRAFT flow can be deleted.

```java
CompletableFuture<DeleteFlow> deleteFlowAsync(
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`DeleteFlow`](../../doc/models/delete-flow.md)

## Example Usage

```java
String flowID = "Flow-ID4";

updateFlowController.deleteFlowAsync(flowID).thenAccept(result -> {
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
  "success": true
}
```

