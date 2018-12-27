> This article will help you to manage the lifecycle of chat controller.

## Lifecycle Events

To get lifecycle events firstly implement the interfacce `ChatEventListener`

```java

void onChatStarted(@Nullable final StatementScope currentScope)

void onChatEnded(@Nullable final StatementScope currentScope)

```

## Lifecycle Methods

### End Chat

To end the current chat you can call the `endChat` method under `ChatController`.

>Note: `endChat` will end current chat only, means, if you started with bot and then moved to live agent when calling `endChat` only the chat with live agent will be ended.

```java
chatController.endChat()
```

### Terminate Chat

In order to terminate the chat you can call the `destruct` method under `ChatController`.

>Note: `destruct` will terminate all the open chats.


```java
chatController.destruct()
```

To terminate the chat with a condition function, call the `destructIf` method and enter anonymous `Function0` in it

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