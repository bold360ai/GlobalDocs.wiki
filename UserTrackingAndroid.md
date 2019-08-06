###### This article will help you to track user activity at the reporting category at the Console.

## tracking user activity
In order to track user activity during chat session, the SDK generates a unique `id` for each device which passed on API requests.

### How to self generate id

In order to set your own `id` do as follows:
```kotlin
val account = BotAccount(API_KEY, ACCOUNT_NAME,
                KNOWLEDGE_BASE, SERVER, CONTEXT_MAP).apply {
                        userId(CUSTOMED_ID)
                } 
                
ChatController.Builder(context)...build(account, ...)
```