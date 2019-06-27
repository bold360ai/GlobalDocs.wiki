# Autocomplete support

## Bot autocomplete component
The SDK provides a standalone bot autocomplete component, `BotAutocompleteFragment`.   
## How to use
### 1. Add to the application
 The `BotAutocompleteFragment` can  be added to an activity or to another fragment as with a regular fragment.
```kotlin
fragmentManager.beginTransaction()
            .add(R.id.root_layout, BotAutocompleteFragment()).commit()
```
### 2. Pass parameters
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

