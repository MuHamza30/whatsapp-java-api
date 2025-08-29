# Media

You can use the following endpoints to upload, retrieve, or delete media:

| Endpoint       | Uses |
| ----------- | ---------- |
| [POST /{phone-number-ID}/media] | Upload media. |
| [GET /{media-ID}] | Retrieve the URL for a specific media item. |
| [DELETE /{media-ID}] | Delete a specific media item. |
| [GET /{media-URL}] | Download media from a media URL. |

#### Reminders

* To use these endpoints, you need to authenticate yourself with a system user access token with the **`whatsapp_business_messaging`** permission.
* If you need to find your phone number ID, see [Get Phone Number ID](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers).
* If you need to find your media URL, see [Retrieve Media URL](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/media#download-media).

#### Support Media Types

| Media       | Supported File Type(s) | Size Limit |
| ----------- | ----------------------- | ---------- |
| `audio`       | <ul><li>`audio/aac`</li><li>`audio/mp4`</li><li>`audio/mpeg`</li><li>`audio/amr`</li><li>`audio/ogg`</li></ul><br> **Note**: only opus codecs, base audio/ogg is not supported | 16MB |
| `document`    | <ul><li>`text/plain`</li><li>`application/pdf`</li><li>`application/vnd.ms-powerpoint`</li><li>`application/msword`</li><li>`application/vnd.ms-excel`</li><li>`application/vnd.openxmlformats-officedocument.wordprocessingml.document`</li><li>`application/vnd.openxmlformats-officedocument.presentationml.presentation`</li><li>`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`</li></ul> | 100MB |
| `image` | <ul><li>`image/jpeg`</li><li>`image/png`</li></ul> | 5MB |
| `sticker` | <ul><li>`image/webp`</li></ul> | 100KB |
| `video` | <ul><li>`video/mp4`</li><li>`video/3sp`</li></ul><br/>**Notes**:<ul><li>Only H.264 video codec and AAC audio codec is supported.</li><li>We support videos with a single audio stream or no audio stream.</li><ul> | 16MB |

#### Get Media ID

To complete some of the following API calls, you need to have a media ID. There are two ways to get this ID:

* **From the API call**: Once you have successfully uploaded media files to the API, the media ID is included in the response to your call.
* **From Webhooks**: When a business account receives a media message, it downloads the media and uploads it to the Cloud API automatically. That event triggers the Webhooks and sends you a notification that includes the media ID.

```java
MediaController mediaController = client.getMediaController();
```

## Class Name

`MediaController`

## Methods

* [Upload Image](../../doc/controllers/media.md#upload-image)
* [Upload Sticker](../../doc/controllers/media.md#upload-sticker)
* [Upload Audio](../../doc/controllers/media.md#upload-audio)
* [Retrieve Media URL](../../doc/controllers/media.md#retrieve-media-url)
* [Delete Media](../../doc/controllers/media.md#delete-media)
* [Download Media](../../doc/controllers/media.md#download-media)


# Upload Image

This request uploads an image as .jpeg. The parameters are specified as **form-data** in the request **body**.

```java
CompletableFuture<UploadImageFormData> uploadImageAsync(
    final String messagingProduct,
    final FileWrapper file,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `String` | Form, Required | - |
| `file` | `FileWrapper` | Form, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`UploadImageFormData`](../../doc/models/upload-image-form-data.md)

## Example Usage

```java
String messagingProduct = "whatsapp";
FileWrapper file = new FileWrapper(new File("dummy_file"), "optional-content-type");
String phoneNumberID = "Phone-Number-ID6";

mediaController.uploadImageAsync(messagingProduct, file, phoneNumberID).thenAccept(result -> {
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
  "id": "<MEDIA_ID>"
}
```


# Upload Sticker

This request uploads a sticker as .webp. The parameters are specified as **form-data** in the request **body**.

```java
CompletableFuture<UploadStickerFileFormData> uploadStickerAsync(
    final String messagingProduct,
    final FileWrapper file,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `String` | Form, Required | - |
| `file` | `FileWrapper` | Form, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`UploadStickerFileFormData`](../../doc/models/upload-sticker-file-form-data.md)

## Example Usage

```java
String messagingProduct = "whatsapp";
FileWrapper file = new FileWrapper(new File("dummy_file"), "optional-content-type");
String phoneNumberID = "Phone-Number-ID6";

mediaController.uploadStickerAsync(messagingProduct, file, phoneNumberID).thenAccept(result -> {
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
  "id": "<MEDIA_ID>"
}
```


# Upload Audio

This request uploads an audio as .ogg. The parameters are specified as **form-data** in the request **body**.

```java
CompletableFuture<UploadAudioFormData> uploadAudioAsync(
    final UploadAudioRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UploadAudioRequest`](../../doc/models/upload-audio-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`UploadAudioFormData`](../../doc/models/upload-audio-form-data.md)

## Example Usage

```java
UploadAudioRequest body = new UploadAudioRequest.Builder(
    "@/local/path/file.ogg;type=audio/ogg",
    "whatsapp"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

mediaController.uploadAudioAsync(body, phoneNumberID).thenAccept(result -> {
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
  "id": "<MEDIA_ID>"
}
```


# Retrieve Media URL

To retrieve your media’s URL, make a **GET** call to **`/{{Media-ID}}`**. Use the returned URL to download the media file. Note that clicking this URL (i.e. performing a generic GET) will not return the media; you must include an access token. For more information, see [Download Media](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/media#download-media).

You can also use the optional query **`?phone_number_id`** for **`Retrieve Media URL`** and **`Delete Media`**. This parameter checks to make sure the media belongs to the phone number before retrieval or deletion.

#### Response

A successful response includes an object with a media URL. The URL is only valid for 5 minutes. To use this URL, see [Download Media](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/media#download-media).

```java
CompletableFuture<RetrieveMediaURL> retrieveMediaURLAsync(
    final String phoneNumberId,
    final String mediaID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberId` | `String` | Query, Required | Specifies that this action only be performed if the media belongs to the provided phone number. |
| `mediaID` | `String` | Template, Required | - |

## Response Type

[`RetrieveMediaURL`](../../doc/models/retrieve-media-url.md)

## Example Usage

```java
String phoneNumberId = "<PHONE_NUMBER_ID>";
String mediaID = "Media-ID0";

mediaController.retrieveMediaURLAsync(phoneNumberId, mediaID).thenAccept(result -> {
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
  "url": "<URL>",
  "mime_type": "image/jpeg",
  "sha256": "<HASH>",
  "file_size": "303833",
  "id": "2621233374848975"
}
```


# Delete Media

To delete media, make a **DELETE** call to the ID of the media you want to delete.

## Prerequisites

- [User Access Token](https://developers.facebook.com/docs/facebook-login/access-tokens#usertokens) with **`whatsapp_business_messaging`** permission
- Media object ID from either uploading media endpoint or media message Webhooks

## Request

[Perform requests in Graph API Explorer](https://developers.facebook.com/tools/explorer/?method=DELETE&path=media_id&version=v8.0)

```java
CompletableFuture<DeleteMedia> deleteMediaAsync(
    final String phoneNumberId,
    final String mediaID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberId` | `String` | Query, Required | Specifies that deletion of the media  only be performed if the media belongs to the provided phone number. |
| `mediaID` | `String` | Template, Required | - |

## Response Type

[`DeleteMedia`](../../doc/models/delete-media.md)

## Example Usage

```java
String phoneNumberId = "<PHONE_NUMBER_ID>";
String mediaID = "Media-ID0";

mediaController.deleteMediaAsync(phoneNumberId, mediaID).thenAccept(result -> {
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


# Download Media

When you retrieve a media URL through the **GET** Media endpoint, you must use a User Access Token to download media content from the URL. If you click the URL from a browser, you will get an access error. <br/>

> **Note**: all media URLs will expire after 5 minutes, you need to retrieve the media URL again if it expires.

## Prerequisites

- [User Access Token](https://developers.facebook.com/docs/facebook-login/access-tokens#usertokens) with **`whatsapp_business_messaging`** permission
- A media URL obtained from retrieving media url endpoint

## Response:

If successful,  you receive the binary data of media saved in **`media_file`**, response headers contain a `content-type` header to indicate the mime type of returned data. For more information, see [Supported Media Types](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/media#supported-media-types).

If media fails to download, you receive a **404 Not Found** response code. In that case, we recommend that you try to [Retrieve Media URL](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/media#retrieve-media-url) and download again. If doing so doesn't resolve the issue, please try to renew the **`USER_ACCESS_TOKEN`** then retry downloading the media.

```java
CompletableFuture<DynamicResponse> downloadMediaAsync(
    final String mediaURL)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mediaURL` | `String` | Template, Required | - |

## Response Type

`DynamicResponse`

## Example Usage

```java
String mediaURL = "Media-URL0";

mediaController.downloadMediaAsync(mediaURL).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

