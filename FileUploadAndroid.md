> This article will help you to upload file with your own implementation.

## Custom File Upload Implementation

1. The defualt state of the typing indication is `enabled`. In order to disable it, add `.disableFileUpload()` at the current `ConversationSettings`.

2. create a custom FileUploadProvider class that would implement the UploadProvider Interface.
Implement `uploadFile` provider function.

>`UploadListener` - The file upload completion which includs:
`onComplete` and `onError`

```java
 private class CustomFileUploadProvider implements UploadProvider  {

        @Override
        public void uploadFile(@NotNull UploadListener callback) {

            // Here, open the file picker and select a file
            // After the file has been successfully uploaded:
            callback.onComplete("file " + filePath + "submitted successfully");

            // if there was an error:
            callback.onError(new NRError("444", "file upload failure"));
        }
    }
```

3. Add the created upload provider to the controller builder:
`.uploadProvider(customFileUploadProvider)`.

## Customising the File Upload UI component

Configuration and override of the `UploadImage` is available at `UserInputUIProvider()`
If one want to customize the upload view location, he would have to override the user input layout.

#### Importent Note: The file upload container has to be an `ImageView` with the id: `upload_view`

For farther information, follow the next [link](https://github.com/bold360ai/GlobalDocs/wiki/AndroidChatCustomizations)