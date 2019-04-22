# Quick Start

In this section, you'll learn how to build a basic conversation application using the bold360ai SDK for iOS.

## Create the Project  

### Set Up a Project in Xcode  

1. Open Xcode and click **start new Xcode Project**:
        ![](images/iOS/conversation/newProj.png)

2. Next, select **Single View Application** and click **Next**:
        ![](images/iOS/conversation/singleView.png)

3. In the dialog screen displayed, enter the relevant details:
        ![](images/iOS/conversation/projDetails.png)

### Import the Native SDK

Go to the desired file (e.g., `ViewController.swift`) and add the line below:

>swift

```swift
import Bold360AI
```

### Setup Chat Controller

>swift

```swift
    var chatController: ChatController!
    var chatControllerDelegate: ChatControllerDelegate!
    var chatHandlerProvider: ChatHandlerProvider!
    var chatViewController: UIViewController!
```

### Setup Live Chat

>swift

```swift
// setup Bold Chat
extension ViewController {
    @IBAction func setupBoldChat(_ sender: Any) {
        // 1. create account & set
        let account = LiveAccount(accessKey: "YOUR_KEY")
        self.chatController = ChatController(account: account)
        // 2.  set controller delegate
        self.chatController.delegate = self
    }
}
```

### Setup Bot Chat

>swift

```swift
// Setup Bot Chat
extension ViewController {
    @IBAction func setupBotChat(_ sender: Any) {
        // 1. create account & set
        let account = self.createAccount()
        self.chatController = ChatController(account: account)
        // 2.  set controller delegate
        self.chatController.delegate = self
    }
    
    func createAccount() -> BotAccount {
        let account = BotAccount()
        account.account = "ACCOUNT"
        account.knowledgeBase = "KNOWLEDGE_BASE"
        account.apiKey = "API_KEY"
        return account;
    }
}
```

#### Use Context

Context is a key-value parameter, so when you create the `BotAccount` object you can set NSDictionary which contains the related context.

``` swift
// Using the context:
botAccount.context = ["someKey": "someValue"]
```

### Add Chat View Controller by Implementing Delegate Methods  

>swift

```swift
extension ViewController: ChatControllerDelegate {
    func didFailLoadChatWithError(_ error: Error!) {
        print(error.localizedDescription)
    }
    
    func shouldPresentChatViewController(_ viewController: UIViewController!) {
        // 4. get chat view controller and show
        self.navigationController?.pushViewController(viewController, animated: true)
    }
}
```

### Code Sample

[bold360ai samples](https://github.com/bold360ai/bold360ai-mobile-samples)