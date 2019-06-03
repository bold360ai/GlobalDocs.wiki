> This article will help you to track user activity at the reporting category at the Console.

# User ID

In order to follow the user activity during the session, the SDK supplies a unique ID for each user's device and using it at the reporting API.

## Create a custom user ID

In order to create a custom user ID use the following setter:

### Example:
```java
        Account account = new BotAccount(API_KEY, ACCOUNT_NAME,
                        KNOWLEDGE_BASE, SERVER, CONTEXT_MAP); 
        account.userId("123");
```