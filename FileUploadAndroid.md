> This article will help you to upload file with your own implementation.

## Controlling the File Upload icon Presentation

The file upload icon presentation is dependant on the app's `conversation settings` which needs to support file upload and the bold console configuration.

At the conversation settings, the defualt state of the File Upload is `enabled`. In order to disable it, add `.disableFileUpload()`.

## Custom File Upload Implementation

1. create a custom `FileUploadProvider` that would implement the `UploadProvider` Interface.

2. In order to pass the instance of the `UploadListener` callback ones can use an interface as presented at the implementation suggestion below.
>`UploadListener` - The file upload completion which includes:
`onComplete` and `onError`

3. Implement the `uploadFile` function in order to present the file chooser.

4. Add the created upload provider to the controller builder:

`.uploadProvider(customFileUploadProvider)`.

## Code Example

```java
static final int FILE_CHOOSER_REQUEST_CODE = randome int;

CustomFileUploadProvider customFileUploadProvider = new CustomFileUploadProvider();

interface uploadListenerProvider {
    UploadListener getUploadListener();
}

private class CustomFileUploadProvider implements uploadListenerProvider, UploadProvider {

    private UploadListener callback;

    @Override
    public UploadListener getUploadListener() {
        return callback;
    }

    @Override
    public void uploadFile(@NotNull UploadListener callback) {
        this.callback = callback;

    // Taken from: Android Documentation - https://developer.android.com/guide/topics/providers/document-provider#search:

        Intent intent = new Intent(Intent.ACTION_OPEN_DOCUMENT);

        intent.addCategory(Intent.CATEGORY_OPENABLE);

        intent.setType("image/*");

        startActivityForResult(intent, READ_REQUEST_CODE);
    }
}

@Override
public void onActivityResult(int requestCode, int resultCode, Intent resultData) {
    super.onActivityResult(requestCode, resultCode, resultData);

    if (requestCode == FILE_CHOOSER_REQUEST_CODE && resultCode == RESULT_OK && resultData != null) {

        Uri fileUri = resultData.getData();

        if (fileUri != null && customFileUploadProvider != null) {
            UploadListener uploadListener = customFileUploadProvider.getUploadListener();
            if (uploadListener != null) {
                uploadListener.onComplete(fileUri);
            }
        }
    }
}


ChatController.Builder chatBuider = new ChatController.Builder(getContext())
                ....

                .uploadProvider(customUploadProvider)
                ....
```

## Customising the File Upload UI component

Configuration and override of the `UploadImage` is available at `UserInputUIProvider()`
If one want to customize the upload view location, he would have to override the user input layout.

#### Importent Note: The file upload container has to be an `ImageView` with the id: `upload_view`

For farther information, follow the next [link](https://github.com/bold360ai/GlobalDocs/wiki/AndroidChatCustomizations)