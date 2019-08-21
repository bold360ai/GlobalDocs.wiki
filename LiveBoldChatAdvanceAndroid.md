## BoldAccount
In order to start a live chat with BOLDs agents, you should create a `BoldAccount` and pass it on ChatController build.
 ```kotlin
  val account = BoldAccount(API_KEY)
  val chatController = ChatController.Builder(context)                                                     
                                     .build(account, ...)
  ```

  ### Passing extra data
  The bold account can be filled with some custmer related extra data.
  With the extra data you can pre-fill the prechat form fields values, you can set the customers language, etc. 
  ```
  BoldAccount(ApiKey).apply{
      addExtraData("language" to "fr-FR", 
                    "departmentID" to 2279019778245965656)
  }