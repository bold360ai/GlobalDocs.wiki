> This article will help you to present your own implementations to chat forms.

## Forms

> Supported forms are: `preChat`, `postChat`, `unavailable`.

### Custom Form Implementation

1. Implement `ChatControllerDelegate`.

```swift
// Declare delegate
ViewController: ChatControllerDelegate
// Set controller delegate
self.chatController.delegate = self
```

2. Implement `shouldPresent` delegate method.

```swift
func shouldPresent(_ form: BrandedForm!, handler completionHandler: (((UIViewController & BoldForm)?) -> Void)!) {
    if (completionHandler != nil) {
        if form.form?.type == BCFormTypePostChat {
            let postVC = self.storyboard?.instantiateViewController(withIdentifier: "postChat") as! PostChatViewController
            postVC.form = form
            completionHandler(postVC)
        } else if (form.form?.type == BCFormTypeUnavailable) {
            let unavailableVC = self.storyboard?.instantiateViewController(withIdentifier: "unavailable") as! UnavailableViewController
            unavailableVC.form = form
            completionHandler(unavailableVC)
        } else {
            completionHandler(nil)
        }
    }
}
```

### Form Submission 
 
### Code Sample

[bold360ai forms samples](https://github.com/bold360ai/bold360ai-mobile-samples/tree/master/iOS/FormsBasicSample)