> This article will help you to upload file with your own implementation.

## File upload default usage

There is a notification `UserEvent.ActionFileUpload` that is being sent from the SDK when the SDK's button has been pressed.

For farther information about the notification subscription [press here](NotificationsSubscriptionAndroid)

#### Customizing the File Upload UI component

Configuration and override of the `UploadImage` is available at `UserInputUIProvider()`
If one want to customize the upload view location, he would have to override the user input layout.

>*Important Note: The file upload container has to be an `ImageView` with the id: `upload_view`*

For farther information about the chat customizations views, [press here](https://github.com/bold360ai/GlobalDocs/wiki/AndroidChatCustomizations)

## Custom upload button

The customer can implement his own upload button but he should hide the SDK's button.

#### Hiding the SDK's default File Upload component:

In order to hide the default component, add the following to the apps `ChatUIProvider`.

```java
uiProvider.getUserInputUIProvider().setEnableUpload(false);
```

#### Checking the Upload feature availability for the current scope:

In order to check if the file upload feature is available for the current scope, the customer needs to use the `isEnable(feature name)` function at the ChatController.

```java
chatController.isEnabled(FileUploadFtr);
```

## Handle the upload

The customer will handle the upload and notify the SDK when it has done by a `UploadEvent`.
The `UploadEvent` inject a system message of the uploaded file.

```java
class AppUploadProvider {

    // Start the file picker activity for result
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

// Returned from the file picker activity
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

    void uploadFile(@NonNull Uri uri, UploadCompletion completion) {

        String fileName = uri.toString();

        Activity activity = getActivity();

        if (activity != null) {
            try (Cursor cursor = getActivity().getContentResolver().query(uri, null, null, null, null)) {
                if (cursor != null && cursor.moveToFirst()) {
                    fileName = cursor.getString(cursor.getColumnIndex(OpenableColumns.DISPLAY_NAME));
                }
            }
            completion.onComplete("the file url for the file " + fileName);
            // upload implementation with completion call
        }
    }
}
```