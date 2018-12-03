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

>objc

```objc
#import "Bold360AI.h"
```

### Code the Conversation Application 

You're now ready to code the conversation application.

#### Declare a `NRChatController` Variable

>swift

```swift
var chatController: NRChatController?
```

>objc

```objc
TBD
```

#### Declare a `AccountParams` Variable

>swift

```swift
var accountParams: AccountParams?
```

>objc

```objc
TBD
```

`AccountParams` exposes many properties, for more info click [here](https://github.com/bold360ai/bold360ai_ios_sdk/wiki/Account-Params)

#### Setup Bot Configuration

>swift

```swift
let config: NRBotConfiguration = NRBotConfiguration()
```

>objc

```objc
TBD
```

`NRBotConfiguration` exposes many configurations, for more info click [here](https://github.com/bold360ai/bold360ai_ios_sdk/wiki/Bot-Configuration)

#### Setup Account Params

>swift

```swift
func setupAccountParams() -> AccountParams {
    let params = AccountParams()
    params.account = _account_
    params.knowledgeBase = _knowledge_base_
    params.apiKey = _api_key_
    params.nanorepContext = _context_
    params.perform(Selector.init(("setServer:")), with: _server_])
        
    return params
}
```

>objc

```objc
TBD
```

#### Set a `NRChatController` Instance

>swift

```swift
self.chatController = NRChatController(account: self.accountParams)
```

>objc

```objc
TBD
```

#### Set `NRBotConfiguration` on `NRChatController`

>swift

```swift
self.chatController.uiConfiguration = self.config
```

>objc

```objc
TBD
```

#### Set Delegates

>swift

```swift
self.chatController.delegate = self
// self.chatController.handOver = self
// self.chatController.speechReconitionDelegate = self
```

>objc

```objc
TBD
```

#### Set `initialize`

>swift

```swift
self.chatController.initialize = { controller, configuration, error in
    if let vc = controller {
        self.navigationController?.pushViewController(vc, animated: true)
    }
}
```

>objc

```objc
TBD
```

### Code Sample

[bold360ai samples](https://github.com/bold360ai/bold360ai-mobile-samples)