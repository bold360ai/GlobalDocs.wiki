This article will help you to add Support Center variation to your project.

# To add Support Center
1. Configure apiKey for your account:
```swift
let account = BotAccount()
account.account = <ACCOUNT>
account.knowledgeBase = <KNOWLEDGE_BASE>
account.apiKey = < API_KEY >
```

2. Add .supportCenter to your faq configurations:
```swift
 NanoRep.shared()?.prepare(with: account)
            NanoRep.shared()?.fetchConfiguration = { (configuration: NRConfiguration?, error: Error?) -> Void in
                guard let config = configuration else {
                    print(error.debugDescription)
                    return
                }
                config.faqPresentationType = .supportCenter
                DispatchQueue.main.async {
                    let widgetViewController = NRWidgetViewController()
                    self.navigationController?.pushViewController(widgetViewController, animated: true)
                }
            }
```