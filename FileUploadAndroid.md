# Add File Upload support

This article will help you to configure your disired file upload mechanism.

The SDK provides an upload mechanism, but enables you to use your own mechanism.

## 1.  Define your file upload trigger

- **Use SDK trigger.**  
The SDK provides an upload trigger which will be positioned inside the input field.    
  - Trigger icon can be changed via ui provider configuration.

    ```kotlin
      uiProvider.chatInputUIProvider.uiConfig.uploadImage(...)
    ```

- **Use your own trigger.**   
  - Disable the display of the SDKs default trigger at the conversation settings. <sub>(By default set to `true`)</sub>

```kotlin
     val settings = ConversationSettings().apply {
            ...
            displayUploadIndication(false)
            ...
     }

    val chatController = ChatController.Builder(this).apply {
            ...
            conversationSettings(settings)
            ...
    }
```



## 2. Define your file upload mechanisem

### Use the SDK's file uploader

- In order to upload the user's selected file, use `chatController.uploadFile`.   
  A `FileUploadInfo` object, should be created for every selected file.

    ```kotlin
        //... user selected the file to upload
        val fileInfo = FileUploadInfo()
        // OR
        val fileInfo = FileUploadInfo(bytes:ByteArray)
        // OR
        val fileInfo = chosenFileUri.toFileUploadInfo(this, fileSizeLimit)

        fileInfo.apply{
            type = ... // as defined in @FileType
            name = ... // can differ from the actual file name
            filePath = ... // actual selected file path
            content = file.readBytes()... // if was not provided on the constructor
        }

        chatController.uploadFile(fileInfo) { uploadResults ->
            //.... got UploadResults and do whatever
            uploadsResults.error?.run{
                Log.e(TAG, "Got an error on ${uploadResults.data.name} file upload: ${uploadsResults.error}")
                ...
            }
        }
    ```
- The Upload results are passed over the provided callback.

### Use your own file uploader

When user selects the file to upload use your uploader to upload the selected file.

**In order to have the upload indication in the chat after the upload has been completed, you should pass event to the `chatController` with the upload results.**

```kotlin
    //... user selected the file to upload

    MyUploader.uploadFile(...){
        //.... do upload stuff

        // pass results to the SDK
        val uploadResults = UploadResults(FileUploadInfo?, NRError?)
        chatController.handleEvent(Upload, new UploadEvent(uploadResult));
    }
```

## Extra

### Checking Upload feature availability
- Insure that the upload is enabled at the Bold Console as explained [here](#Bold-Console-configuration)
- Check if the file upload feature is available for the current scope.

    ```kotlin
    chatController.isEnabled(ChatFeatures.FileUpload);
    ```


### Listening to upload notifications

One can listen to files upload events via the `ChatController`, by registering to the available uploads notifications he needs.

```kotlin
chatController.subscribeNotifications(notifiableImpl:Notifiable,
                    Notifications.UploadEnd, Notifications.UploadStart,
                    Notifications.UploadProgress, Notifications.UploadFailed)

// Notifiable implementation (notifiableImpl):
{
    ...

    override fun onNotify(notification: Notification, dispatcher: DispatchContinuation) {

        when (notification.notification) {
            Notifications.UploadStart,
            Notifications.UploadEnd,
            Notifications.UploadFailed -> {
                (notification as UploadNotification).apply {
                    // uploadInfo:FileUploadInfo member is available
                    ...
                }
            }

            Notifications.UploadProgress -> {
                (notification as ProgressNotification).apply {
                    // uploadInfo:FileUploadInfo member is available
                    // progress:Int member is also available
                    ...
                }
            }
        }
    }
}
```

### Customizations

#### Uploads progress indication

- <u>**Using SDK provided progress indication**</u>    
Enables customizations of bar location and other visual properties, as declared in `UploadsCmpAdapter` interface.

    ```kotlin
    // display uploads summary bar as floating component which also displays
    // notifications of start and stop of uploads
    chatUIProvider.uploadsCmpUIProvider.configure = { adapter:UploadsCmpAdapter->
        adapter.apply {
            ...            
        }
    }
    ```

- <u>**Using overriding customed component**</u>   
One can create a customed uploads progress component and display it while uploads progress.

    ```kotlin
    chatUIProvider.uploadsCmpUIProvider.overrideFactory =
            object: UploadsbarCmpUIProvider.UploadFactory {
                override fun create(context: Context): UploadsCmpAdapter {
                    return .... // create customed component
                }
            }
    ```
      
    - In order to notify the SDK that the component done with the uploads display and should be removed, pass `CmpEvent` to the `ChatController`:

        ```kotlin
        chatController.handleEvent(CmpEvent.EventName,
                        CmpEvent(ComponentType.UploadsStripCmp, CmpEvent.Idle))
        ```
    - uploadsCmpUIProvider.configure settings will apply to your customed component as well.

#### Upload outgoing bubble

- <u>**File type images**</u>   
Icons can be override by providing new drawable resources in app resources with the following ids: _picture_ico, default_ico, excel_ico, archive_ico._

##

## Bold Console configuration

In order to enable the Mobile SDK file upload feature, the Bold administrator must enable it for the current department's Chat Window as follows:

![](./images/Android/ai-console-upload.png)