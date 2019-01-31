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

>`BrandedForm` - Contains all the data needed to present the form: fields, branding map, etc...

>`completionHandler` - The form completion block. 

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

### Form Lifecycle

To dismiss form, end user should submit form or tap on back button.

>Note: bold360ai SDK must be notified about the dismiss reason.

1. Implement `BoldForm`.

```swift
// Declare delegate
FormName: BoldForm
// Implement property
var delegate: BoldFormDelegate! {
    get {
        return formDelegate
    }
    set(delegate) {
        formDelegate = delegate
    }
}
```

>Form Submission 

*Please Notify When Form Submit Button Was Tapped*

```swift
self.delegate.submitForm(brandedForm)
```

>Form Cancelation

*Please Notify When Back Button Was Tapped To Dismiss Form.* 

```swift
self.delegate.didDismissForm(self)
```
 
### Code Sample

[bold360ai forms samples](https://github.com/bold360ai/bold360ai-mobile-samples/tree/master/iOS/FormsBasicSample)