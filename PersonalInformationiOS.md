## Personal Information

![](https://raw.githubusercontent.com/wiki/bold360ai/bold360ai_ios_sdk/Extra%20Data.png)


```ObjectiveC
@protocol NanorepPersonalInfoHandler <NSObject>

// Invoked before form is being presented
- (void)personalInfoWithExtraData:(NSDictionary *)extraData channel:(NRChanneling *)channel completionHandler:(void(^)(NSDictionary *formData))handler;

// Invoked when user submit
- (void)didFetchExtraData:(ExtraData *)formData;

// On success
- (void)didSubmitForm;

// On cancel
- (void)didCancelForm;

// On failure
- (void)didFailSubmitFormWithError:(NSError *)error;

 // (optional) Enable / Disable Popup confirmation (default is true)
- (BOOL)shouldPresentConfirmationPopupForChannel:(NRChanneling *)channel;

@end
```


### How to handle extra data

```ObjectiveC
AccountParams *account = [AccountParams new];
    account.account = @"nanorep";
    account.knowledgeBase = @"English";
    [[NanoRep shared] prepareWithAccountParams:account];
    __weak ViewController *weakSelf = self;
    [NanoRep shared].fetchConfiguration = ^(NRConfiguration *config, NSError *err) {
        if (err) {
            NSLog(@"ERROR ::%@", err);
        } else {
            dispatch_async(dispatch_get_main_queue(), ^{
                weakSelf.widgetController = [NRWidgetViewController new];

                // infoHandler is responsible on the extra data process
                weakSelf.widgetController.infoHandler = weakSelf;

                [weakSelf presentViewController:weakSelf.widgetController animated:YES completion:nil];
            });
        }
    };
```