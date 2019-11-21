# Incoming chat component

## Readmore indication <sub><sup>(configurable only)</sub></sup>
- `readmore` indication view is configurable via `ReadmoreAdapter`, as follows:   

```kotlin
ChatUIProvider(context).apply {
    
    chatElementsUIProvider.incomingUIProvider.readmoreUIProvider.configure = { 
        adapter:ReadmoreAdapter -> 
        
        adapter.apply {
            alignReadmore(...)
            setReadmoreStyle(...)
            ...
        }
    }        
}
```
- `readmore` indication text, is a string resource (`R.string.read_more`), and can be override by the integrating app.

### Persistent options
Incoming bot response can have persistent options. Those options will not dissappear after user selection.   
#### How to customize
This kind of incoming element can be customized by overriding default implementation of the PersistentOptionsUIProvider.
- The options style can be configured by `PersistentOptionsUIProvider.optionsStyleConfig`   
- The wrapping bubble can be customized by `PersistentOptionsUIProvider.contentStyleConfig`
  ```kotlin
  ChatUIProvider(context).apply {
      
      chatElementsUIProvider.incomingUIProvider.persistentOptionsUIProvider.apply {
          // customize options text style:
          optionsStyleConfig = StyleConfig(...)
          
          // customize the wrapping bubble look:
          contentStyleConfig = { adapter -> 
              adapter.textBackground(...)
              
              // do more adjustments
          }
      }    
  }
  ```

- Options look can also be customized by override as follows:
```kotlin
ChatUIProvider(context).apply {
    
    chatElementsUIProvider.incomingUIProvider.persistentOptionsUIProvider.overrideFactory = 
                object : UIInfoFactory {
                    override fun info(): ViewInfo {
                        /* return your own ViewInfo object - 
                                which defines the layout resource for the options */
                    }
                }
}
```

### QuickOptions

Incoming bot response can have quick options. Those options will dissappear after user selection.
Channels are escalation options that are configured at the Bold360ai console.
At the SDK, the channels behavior is as the quick options and they are aligned together with them.

#### How to customize
This kind of incoming element can be customized by overriding default implementation of the QuickOptionUIProvider.

The margins of the quick options can be configured by:

- The margin between the options can be configured by `quickOptionsUIProvider.optionsMargin`
- The start margin of the options can be configured by `quickOptionsUIProvider.startMargin`

```kotlin
uiProvider.chatElementsUIProvider
    .incomingUIProvider.quickOptionsUIProvider.apply { 
            optionsMargin = 20
            startMargin = 20
    }

```

- Options look can be customized by override as follows:

```kotlin
ChatUIProvider(context).apply {
    
    chatElementsUIProvider.incomingUIProvider.quickOptionsUIProvider.overrideFactory = 
        object : QuickOptionUIProvider.QuickOptionsFactory {
            override fun info(): ViewInfo {
                 /* return your own ViewInfo object - 
                                which defines the layout resource for the options */
            }
        }
```

### Channels

Channels are user escalation actions that can be configured a the Bold360ai console.
Channels can be presented at the Chat as part of the quick options (and there behavior is the same) or at the Article view.

The channels icons are configurable via the Bold360ai console:

![](images/Android/ai-console-channeling-icons.png)

If no icon has been defined at the console, the SDK applies its own default icons.

In order to change those defaults, override the next drawable rescources:

- Phone : `R.drawable.call_channel`
- Chat : `R.drawable.chat_channel`
- Ticket: `R.drawable.email_channel`

- The function that returns the default icons `generateDefaultChannelImage` can also be overrided:

```kotlin

ChatUIProvider(context).apply {

    chatElementsUIProvider.incomingUIProvider.quickOptionsUIProvider.overrideFactory =
        object : QuickOptionUIProvider.QuickOptionsFactory {
            override fun generateDefaultChannelImage(context: Context, channelType: Int): Drawable? {
                 /* This is the function that returns the default channel icons */
            }
        }
```