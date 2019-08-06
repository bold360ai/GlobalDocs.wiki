###### <sup> This article will help you customize initial chat view UI, and instruct you how to change UI on runtime according to live data. </sup> 
##
## Customizing UI components 
ChatController expects to have an instance of `ChatUIProvider`. This class defines the chat UI components; Creates and customize the views used by the SDK.   
In order to change and override provided SDK provided implementations and customizations, one need to pass his own customed `ChatUIProvider` instance on `ChatController.Builder`. 
```kotlin
    // creating the provider instance:
    ChatUIProvider uiProvider = ChatUIProvider(context).apply{

        // change the chat screen background:
        setChatBackground(context.getResources().getDrawable(R.drawable.bkg_bots));

        // changing default properties for the incoming bubble views:
        chatElementsUIProvider.incomingUIProvider.configure = { adapter ->
            adapter.apply {
                setAvatar(...)
                setTextStyle(...)
            }
        }

        // overriding feedback view factory:
        chatElementsUIProvider.incomingUIProvider
                .feedbackUIProvider.overrideFactory = MyFeedbackFactory()


        ... // apply more customizations
    }

    ChatController.Builder(context)
                        .chatUIProvider(uiProvider)
                        ...
                        .build(...) 
```
All UI providers extends `UIProvider` abstract class. This class dictates the
2 available ways to influence the display of UI components:   
- #### Configure -   
  Enables to set values to the configuration adapter. Those values will be used on View creation for all views of 
  the specific type. In order to change provided SDK configurations, change the `configure` method implementation.
  ```kotlin
  // method signature:
  open var configure: ((Adapter) -> Adapter)

  // applying custom implementation
  chatUIProvider.chatElementsUIProvider.incomingUIProvider.configure = { adapter ->
      adapter.setAvatar(Context.resources.getDrawable(R.drawable.my_avatar))
  }
  ```

- #### Override -   
    Enable developer to provide his own implementation of views.   
    Overriding is enabled in 2 main ways:
    1. By providing custom views that implement a specific interface.    
        ###### <U>sample:</U> Provide a new implementation for the feedback view by implementing the `FeedbackUIAdapter` interface.
        ```kotlin
        class MyFeedbackFactory : FeedbackUIProvider.FeedbackFactory{
            override fun create(context: Context, feedbackDisplayType: Int): FeedbackUIAdapter {
                return new FeedbackViewDummy(context);
            }
        }

        chatUIProvider.chatElementsUIProvider.incomingUIProvider.feedbackUIProvider.overrideFactory = MyFeedbackFactory()
        ```

    2. By providing a different layout resource file, in the form of `ViewInfo` object.   
        ```kotlin
        class MyUserInputProvider : ChatUIProvider.ChatUIFactory{
            override fun userInputInfo(): ViewInfo {
                return ViewInfo(R.layout.layout_name, R.id.custom_input_container)
            }
        }

        chatUIProvider.overrideFactory = MyUserInputProvider();
        ```