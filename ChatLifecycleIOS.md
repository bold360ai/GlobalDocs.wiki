> This article will help you to manage the lifecycle of chat controller.

## Lifecycle Events

To get lifecycle events firstly register to `ChatControllerDelegate` then implement `didUpdate` method.

>ChatStateEvent: To get `ChatStateEvent` options open `ChatStateEvent.h` file.

```swift
func didUpdateState(_ event: ChatStateEvent!) {
        switch event.state {
        case .preparing:
            print("ChatPreparing")
        case .started:
            print("ChatStarted")
        case .accepted:
            print("ChatAccepted")
        case .ending:
            print("ChatEnding")
        case .ended:
            print("ChatEnded")
        case .unavailable:
            print("ChatUnavailable")
        }
    }
```

### Unavailable Case

>Note: For `unavailable` state you will get `ChatStateUnavailableEvent`

On this case you should use casting to get from `ChatStateEvent` the `ChatStateUnavailableEvent`.

## Lifecycle Methods

### End Chat

To end the current chat you can call the `endChat` method under `ChatController`.

>Note: `endChat` will end current chat only, means, if you started with bot and then moved to live agent when calling `endChat` only the chat with live agent will be ended.

>swift

```swift
self.chatController.endChat()
```

### Terminate Chat

To terminate the chat you can call the `terminate` method under `ChatController`.

>Note: `terminate` will terminate whole chat controller.

>swift

```swift
self.chatController.terminate()
```

### Code Sample

[bold360ai samples](https://github.com/bold360ai/bold360ai-mobile-samples)