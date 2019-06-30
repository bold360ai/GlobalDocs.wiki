# Autocomplete support

## Bot autocomplete component
The SDK provides a standalone bot autocomplete component, `BotAutocompleteFragment`.   
## How to use
### 1. Create autocomplete parameters
`BotAutocompleteFragment` uses `BotCompletionViewModel` to get its parameters.
`BotCompletionViewModel` should be obtained from `ViewModelProvider`, and customed as needed.   
#### - Obtaining `BotCompletionViewModel`
  When obtaining the `BotCompletionViewModel`, use the containing activity as the source for the ViewModelProvider.   
  ```kotlin
  // when fragment's parameters are filled by a fragment:
  val botViewModel = ViewModelProviders.of(activity!!).
                                get(BotCompletionViewModel::class.java)

  // when fragment's parameters are filled by the activity:
  val botViewModel = ViewModelProviders.of(this).
                                get(BotCompletionViewModel::class.java)                                
  ```
#### - Setting `BotCompletionViewModel` values                                
```kotlin

val botViewModel = ...

val account = BotAccount(...)
botViewModel.botChat.account = account 
// or set the botViewModel.botChat, if there's already an active instance 
// botViewModel.botChat = myBotChatInstance
```

### 2. Add to the application
 The `BotAutocompleteFragment` can  be added to an activity or to another fragment as with a regular fragment.
```kotlin
fragmentManager.beginTransaction()
            .add(R.id.root_layout, BotAutocompleteFragment()).commit()
```

#### 3. Optional - Listening to events
Set your implementation of `BotAutocompletionListener` in `BotCompletionViewModel` object.
```kotlin
// obtaining the BotCompletionViewModel object
val botViewModel =  ...

// sets my listener to be used by the fragment as parameter:
botViewModel.botCompletionListener = object : BotAutocompletionListener{
    override fun onError(error: NRError) {
        //... do something
    }

    override fun onAutocompleteSelected(articleId: String, selected: Spannable,
            getArticle: (articleId: String, onReady: ((ArticleFetchResult) -> Unit)?) -> Unit) {
        // a method reference to a "getArticle" method is passed over selection listening
        // The fragment provides a "getArticle" method as well that can be used.
    }
}
```
---

## Tip
In order to preseve the completion state and the conversation do the following:
1. Do not re-create the BotAutocompleteFragment, if already exists on your `FragmentManager/ChildFragmentManager`.
```kotlin
private fun createAutocompleteFrag() {
    // when the BotAutocompleteFragment added as a child fragment:
    childFragmentManager.beginTransaction().apply {
            childFragmentManager.findFragmentByTag("autocompleteFrag")?.run { this@apply.attach(this) }?.commit()
            // if the fragment is aready exists just re-attach it - exp: on screen rotation
                    ?: run {
                        add(R.id.root_layout, BotAutocompleteFragment(), "autocompleteFrag")
                        .commit()
                        // else create it and add/replace it 
                    }
        }
}
```
2. Do not override the BotAccount on the `BotCompletionViewModel` object if already exists.
```kotlin
val botViewModel = ViewModelProviders.of(activity!!).get(BotCompletionViewModel::class.java);
        
if (!botViewModel.botChat.hasSession) {
    botViewModel.botChat.account = BotAccount(
        "8bad6dea-8da4-4679-a23f-b10e62c84de8",
        "jio",
        "Staging_Updated",
        "qa07"
    )
}
```
