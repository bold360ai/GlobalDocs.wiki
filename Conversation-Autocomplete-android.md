# Autocomplete support

## Bot autocomplete component
The SDK provides a standalone bot autocomplete component, `BotAutocompleteFragment`.   
### How to use
The `BotAutocompleteFragment` can  be added to an activity or to another fragment as with a regular fragment.
```kotlin
fragmentManager.beginTransaction()
            .add(R.id.root_layout, BotAutocompleteFragment()).commit()
```
### Passing parameters
When `BotAutocompleteFragment` loads, it requests its parameters from the `ViewModelProvider`, as a `BotCompletionViewModel` object. The `BotCompletionViewModel` object can be obtained in the creating component (activity/fragment) and be filled with needed parameters.   
#### Obtaining `BotCompletionViewModel`
When obtaining the `BotCompletionViewModel`, use the containing activity as the source for the ViewModelProvider.   
```kotlin
ViewModelProviders.of(activity!!).
                                get(BotCompletionViewModel::class.java)
```
#### Passing parameters with `BotCompletionViewModel                                
```kotlin
val account = BotAccount(...)
// when the components creation is activated from a fragment:
val botViewModel = ViewModelProviders.of(activity!!).
                                get(BotCompletionViewModel::class.java)
botViewModel.botChat.account = account 
// or set the botViewModel.botChat, if there's already an active instance 
// botViewModel.botChat = myBotChatInstance
```
#### Listening to autocomplete events
Pass implementation of `BotAutocompletionListener` on the above mentioned `BotCompletionViewModel` object.
```kotlin
val botViewModel = ViewModelProviders.of(activity!!).
                                get(BotCompletionViewModel::class.java)
...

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

