> This article will take you through the lifecycle of chat controller.

## Lifecycle Events

To get lifecycle events implement the interface `ChatEventListener`, and pass it on the `ChatController` builder.

```kotlin
fun onChatStateChanged(stateEvent: StateEvent)
```

## Lifecycle Events

### Preparing
Once the chat creation has started, StateEvent will be passed on method `onChatStateChanged` with state `StateEvent.Preparing`

### Started
When the chat was successfully started (not yet accepted by agent) a `StateEvent.Started` event will be passed.   
At this point the User can start posting messages on the chat, those will be received by the accepting agent.   

### Accepted
When an agent accepted the users chat initiation, an event will be passed `StateEvent.Accepted`. Agent will receive all previous posted messages.   

### Ended
When the chat was ended an event `StateEvent.Ended` will be passed.

### There are 2 extra events that will be passed to `onChatStateChanged`:
- ### `StateEvent.ChatWindowLoaded`   
  will be triggered once the chat fragment was loaded and ready to display chat elements and receive injections.
- ### `StateEvent.ChatWindowDetached` .  

### Terminate Chat

In order to terminate the chat you can call the `destruct` method under `ChatController`.

>Note: `destruct` will terminate all the open chats.


```java
chatController.destruct()
```

To terminate the chat with a condition function, call the `destructIf` method and enter anonymous `Function0` inside.

### Implementation example

```java
    @Override
    public void onChatEnded(@Nullable final StatementScope currentScope) {
        if (currentScope != null) {
            boolean destructed = chatController.destructIf(new Function0<Boolean>() {
                @Override
                public Boolean invoke() {
                    return !chatController.hasOpenChats();
                }
            });

            if (currentScope == StatementScope.BoldScope()) {
                menu.getItem(0).setVisible(false);
            }

            if (destructed) {
                getFragmentManager().popBackStack();
            }
        }
    }
```