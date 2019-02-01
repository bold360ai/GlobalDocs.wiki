This section describes the different operations you can perform with the history service.

## Supported History Features

* **Fetch** - fetches history from DB.
* **Store** - stores history item.
* **Remove** - removes history item. 
* **Update** - updates history item 
  > For Example: on failure history item can be updated to success.

## Known Limitations

* History management is currently not provided by the SDK, <br />
  it should be done by the using app. 

## Overview

### Simple Flow  

![](images/iOS/history_SD.png)
<details>
  <summary>UML internal code</summary>

```
@startuml

== Load Conversation ==

APP -> NRBotConfiguration: new
APP -> NRBotConfiguration: set chatContentURL
NRBotConfiguration --> APP: configuration
APP -> NRConversationalViewController: new(accountParams)
NRConversationalViewController --> APP: controller

== Conform to protocol ==

note over APP, NRConversationalViewController #aqua
	conform to HistoryProvider
end note

APP -> NRConversationalViewController: set historyProvider

== Load History ==

NRConversationalViewController -> APP: fetch
APP --> NRConversationalViewController: array of history elements of type (StorableChatElement)
NRConversationalViewController -> NRConversationalViewController: Loading History Elements

== Manage History ==

NRConversationalViewController -> APP: store
APP -> APP: Add item to DB
NRConversationalViewController -> APP: update
APP -> APP: Update item on DB

@enduml
```
</details>

## Usage  

### General API Notes  

The following classes/interfaces are the public API for history managment:

* **`NRConversationalViewController`** - Use this class to set `HistoryProvider`.
*  Implement **`StorableChatElement`** to have your own storable chat element. (**optional**) 

### Basic Implementation

1. Create conversation view (`[NRConversationalViewController`)

```swift
let config: NRBotConfiguration = NRBotConfiguration()
config.chatContentURL = URL.init({YOUR_CONTENT_URL})
config.withNavBar = true

let controller: NRConversationalViewController =
NRConversationalViewController(accountParams: {YOUR_ACCOUNT_PARAMS})
controller.configuration = config
```

2. Conform to & Set `HistoryProvider`
 
```swift
controller.historyProvider = self
```

3. Implement `HistoryProvider` Functions

```swift
func fetch(_ from: Int, handler: (([Any]?) -> Void)!) {
    print("fetch")
}

func store(_ item: StorableChatElement) {
    print("store")
}

func remove(_ timestampId: TimeInterval) {
    print("remove")
}

func update(_ timestampId: TimeInterval, newTimestamp: TimeInterval, status: StatementStatus) {
    print("update")
}
``` 
4. Present `NRConversationalViewController`

```swift
self.present(controller, animated: true, completion: nil)
```
