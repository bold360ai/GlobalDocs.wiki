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
2. Set AccountProvider:
```swift
chatController.accountProvider = self
```
