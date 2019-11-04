# Account Provider
 This article will help you to pass account data when escalating from botChat to liveAgent.
## Register to protocol
Firstly register to `AccountProvider` 
```swift
class BotDemoViewController: UIViewController, AccountProvider
var liveAccount: LiveAccount!
```
Then create LiveAccount:
```swift
// for example create live account.
liveAccount = LiveAccount()
```
## To add account information
1. Add data:
```swift
liveAccount.extraData.initial_question = "{INITIAL_QUESTION}"
or
liveAccount.extraData.setExtraParams(["first_name":"{FIRST_NAME}","address":"{ADDRESS}"])
```
**Tip**

_For the setExtraParams() method:
Existing keys values are being overided and new keys are created with the custom_ prefix
 The default keys are listed in https://developer.bold360.com/help/EN/Bold360API/Bold360API/c_bc_sdk_ios_core_integration_chat_session.html_

2. Set AccountProvider:
```swift
chatController.accountProvider = self
```
