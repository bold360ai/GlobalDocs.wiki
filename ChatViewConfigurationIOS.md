> This article will help you customize initial chat view UI.

## Setup Chat Configuration

Create `ChatConfiguration` instance and set the properties you are interested in.

>Note: For all `ChatConfiguration` properties, open the header file.

>swift

```swift
let viewConfig = ChatConfiguration();
viewConfig.backgroundColor = UIColor.red;
viewConfig.incomingBotConfig.backgroundColor = UIColor.red;
```

>objc

TBD

## Set Chat Configuration

After `ChatConfiguration` creation assign it to `viewConiguration` under `NRChatController`.

```swift
self.chatController.viewConiguration = viewConfig;
```

>objc

TBD

### Code Sample

[bold360ai samples](https://github.com/bold360ai/bold360ai-mobile-samples)