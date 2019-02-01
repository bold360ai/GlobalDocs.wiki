> This article will help you customize initial chat view UI.

### Set Chat View UI Customizations

>Note: For all `ChatConfiguration` properties, open the header file.

```swift
        /// Example for configurations
        self.chatController.viewConfiguration.chatViewConfig.backgroundColor = UIColor.lightBlue()
        self.chatController.viewConfiguration.chatViewConfig.backgroundImage = UIImage(named: "ww_back_light")
        self.chatController.viewConfiguration.chatViewConfig.dateStampColor = UIColor.black
        self.chatController.viewConfiguration.outgoingConfig.dateStampColor = UIColor.black
        self.chatController.viewConfiguration.incomingBotConfig.dateStampColor = UIColor.black
        self.chatController.viewConfiguration.outgoingConfig.avatar = UIImage(named: "icon")
        self.chatController.viewConfiguration.incomingBotConfig.avatar = UIImage(named: "nrIcon")
        self.chatController.viewConfiguration.incomingBotConfig.textColor = UIColor.blue
        self.chatController.viewConfiguration.incomingBotConfig.backgroundColor = UIColor.white
        self.chatController.viewConfiguration.outgoingConfig.backgroundColor = UIColor.purple
        self.chatController.viewConfiguration.quickOptionConfig.backgroundColor = UIColor.cyan;
```

### Code Sample

[bold360ai samples](https://github.com/bold360ai/bold360ai-mobile-samples)