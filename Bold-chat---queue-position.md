# Bold chat Queue
## Info
When user starts a bold chat session until and agent is assigned to the users chat and accept it . the chat can be added to a queue. When previous chats will end the users chat will be promoted in the queue until position 0, means the chat is no longer in the queue and the chat is waiting for agent acceptance.
User can end the chat while in the queue (`StateEvent.InQueue`) or while waiting for acceptance (`StateEvent.Pending`). The user will be presented with unavailability form if enabled otherwise a message.

### How to enable support
1. Enable "automatic distribution" is bold console.   
Some configurations can be changed, like queue limit, agent concurrent chat limit etc.
2. Enable `Show queue position` in order to be notified on user position in queue.

### Queue Component
Queue position UI display is provided by the SDK. The component can be configured (text size font etc) or be override if programmer wants his own implementation.
`QueueCmpAdapter` interface should be implemented by the overriding component.    

#### How to Configure
provide `configure` method for `ChatUIProvider.queueCmpUIProvider`
```kotlin
chatUIProvider.queueCmpUIProvider.configure = { adapter -> 
    adapter.setBackground(drawable)
    adapter.setStyleConfig(StyleConfig(12, context.resources.getColor(R.color.colorTextLight)))
...
}
```
#### How to override
Set a new implementation for the overrideFactory member.


