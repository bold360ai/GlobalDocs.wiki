# Quick Start

In this section, you'll learn how to build a basic conversation application using the bold360ai SDK for Android.

## Create a Project  

### Starting chat with bot  

**a) Create BotAccount object and add the chat fragment to the activity.**

```java
BotAccount botAccount = new BotAccount(api_key, account_name,
                        knowledge_base, server, context);
```  

>BotAccount constructor receives the following parameters: account_name, knowledge_base, api_key and server.

**api_key** (mandatory) is the key that is being sent to the server for authorization.

**account_name** (mandatory) is the name used to identify the account (for example: Jio).

**knowledge_base** (mandatory) is used to identify the knowledge base we are trying to access.

**server** is the server the requests are being sent to

**context** (optional) is used to filter results depending on user's parameters

---

**b) Create ChatController object.**

 chatController object is used for interacting between the application and the chat SDK.

see the example below

---

**c) Add the chat fragment to the activity.**

In order to receive and add the chat fragment, we need to implement the ChatLoadedListener interface and pass its implementation to the build() method.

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