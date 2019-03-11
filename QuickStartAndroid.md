# How to use the Android SDK

### Starting Chat  

**a) Create BotAccount object that provides the data of the target bot.**

```java
BotAccount botAccount = new BotAccount(api_key, account_name,
                        knowledge_base, server, contexts);
```  

>BotAccount constructor receives the following parameters: account_name, knowledge_base, api_key and server.

**api_key** (mandatory) is the key that is being sent to the server for authorization.

**account_name** (mandatory) is the name used to identify the account

**knowledge_base** (mandatory) is used to identify the knowledge base we are trying to access.

**server** is the server the requests are being sent to

**contexts** (optional) is used to filter results depending on user's parameters, for example:
```java
Map<String, String> conversationContext = new HashMap<>();
conversationContext.put("ContextKey", "ContextValue");
botAccount.setContexts(conversationContext)
```

---

**b) Create ChatController object.**

ChatController handles the creation of the chat and is used for interactions with the chat SDK.

see the example below

---

**c) Add the chat fragment to the activity.**

In order to receive and add the chat fragment, we need to implement the ChatLoadedListener interface. We pass the implementation to the build() method.

```java
new ChatController.Builder(Context).build(botAccount, new ChatLoadedListener() {
      @Override
      public void onComplete(ChatLoadResponse result) {
        Fragment chatFragment = null;
          if (result.getError() == null) {
              chatFragment = result.getFragment();
          }

          getFragmentManager().beginTransaction()
                  .replace(R.id.content_main, chatFragment, CONVERSATION_FRAGMENT_TAG)
                  .addToBackStack(null)
                  .commit();
      });
```

---

### Code Sample

[bold360ai samples](https://github.com/bold360ai/bold360ai-mobile-samples)