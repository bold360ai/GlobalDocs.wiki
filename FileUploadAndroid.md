> This article will help you to upload file with your own implementation.

There are several ways to handle file upload:

## File upload default usage

There is a notification `UserEvent.ActionFileUpload` that is being sent from the SDK when the SDK's button is being clicked.

For farther information about the notification subscription [click here](NotificationsSubscriptionAndroid)

## Custom upload button

The customer can implement his own upload button but he should hide the SDK's button.

In order to hide the SDK's `FileUpload` component, add the following at the apps `ChatUIProvider`:

```java
uiProvider.getUserInputUIProvider().setEnableUpload(false);
```

## Handle the upload

The customer will handle the upload and notify the SDK when it has done by a `UploadEvent`.
The `UploadEvent` inject a system message of the uploaded file.

```java
class AppUploadProvider {

    void pickFile() {

        Intent intent = new Intent(Intent.ACTION_OPEN_DOCUMENT);
        intent.setType("*/*");
        intent.addCategory(Intent.CATEGORY_OPENABLE);
        try {
            startActivityForResult(
                    Intent.createChooser(intent, "Select a File to Upload"),
                    FILE_UPLOAD_REQUEST_CODE);

        } catch (ActivityNotFoundException e) {
            Toast.makeText(getContext(), com.nanorep.convesationui.R.string.FileChooserError, Toast.LENGTH_LONG).show();
        }
    }
}

@Override
public void onActivityResult(int requestCode, int resultCode, Intent resultData) {
    super.onActivityResult(requestCode, resultCode, resultData);

    if (requestCode == FILE_UPLOAD_REQUEST_CODE && resultCode == RESULT_OK && resultData != null) {
        Uri fileUri = resultData.getData();

        if (fileUri != null) {

            // Upload with the app's upload handler from on from the SDK's upload button/ app's upload button:
            AppUploadHandler uploadHandler = new AppUploadHandler();

            uploadHandler.uploadFile(fileUri, new UploadCompletion(){
                @Override
                public void onError(@NotNull NRError error) {
                    chatController.handleEvent(Upload, new UploadEvent(UploadEvent.failure, error.getReason()));
                }

                @Override
                public void onComplete(String result) {
                    chatController.handleEvent(Upload, new UploadEvent(UploadEvent.success, result));
                }
            });
        }
    }
}

// custom upload implementation
private class AppUploadHandler {
    void uploadFile(Uri uri, UploadCompletion completion) {
        completion.onComplete("The file " + uri.toString() + " has been uploaded");
        // upload implementation with completion call
    }
}
```

create a custom `FileUploadProvider` to handle the presentation of the file selection and invoking the `callback`.

## Customizing the File Upload UI component

Configuration and override of the `UploadImage` is available at `UserInputUIProvider()`
If one want to customize the upload view location, he would have to override the user input layout.

#### Importent Note: The file upload container has to be an `ImageView` with the id: `upload_view`

For farther information, follow the next [link](https://github.com/bold360ai/GlobalDocs/wiki/AndroidChatCustomizations)