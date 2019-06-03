> This article will help you to track user activity at the reporting category at the Console.

# User ID

In order to follow the user activity during the session, the SDK supplies a unique ID for each user's device and using it at the reporting API.

## Create a custom user ID

In order to create a custom user ID, add it with the key *`user_id`* to the app's `SharedPreferences`.

### Example:
```java

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ...
        Account account = new BotAccount(API_KEY, ACCOUNT_NAME,
                        KNOWLEDGE_BASE, SERVER, CONTEXT_MAP); 
        account.userId("123");
        ...
    }
}

```