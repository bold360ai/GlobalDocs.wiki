> This article will help you to configure and customize your SDK implementation.

## ChatUIProvider

In order to customize the SDK, one should create an instance of the `ChatUIProvider`.

After such an instance has been created, it needs to be passed to the `ChatController` by its builder:

```java

@NonNull
    private ChatController createChat(Account account) {

    ChatUIProvider appChatUIProvider = customiseChatUI();

    return new ChatController.Builder(getContext())
            .conversationSettings(settings)
            ...
            ...
            ...
            .chatUIProvider(appChatUIProvider)
            ...
            ...
            ...
            .build(account, new ChatLoadedListener() {
                @Override
                public void onComplete(ChatLoadResponse result) {
                    openConversationFragment(result.getFragment());
                    if (result.getError() != null) {
                        onError(result.getError());
                    }
                }
            });
    }
```

A full `ChatUIProvider` class implementation example:

```java
    private ChatUIProvider customiseChatUI() {
        final Context context = getContext();
        if(context == null) return null;

        ChatUIProvider uiProvider = new ChatUIProvider(context);

        uiProvider.setChatBackground(context.getResources().getDrawable(R.drawable.bkg_bots));

        IncomingElementUIProvider incomingUIProvider = uiProvider.getChatElementsUIProvider().getIncomingUIProvider();

        incomingUIProvider
                .setConfigure(new Function1<BubbleContentAdapter, BubbleContentAdapter>() {
                    @Override
                    public BubbleContentAdapter invoke(BubbleContentAdapter bubbleContentAdapter) {
                        bubbleContentAdapter.setAvatar(context.getResources().getDrawable(R.drawable.mr_chatbot));

                        return bubbleContentAdapter;
                    }
                });

        incomingUIProvider
                .setCustomize(new Function2<BubbleContentAdapter, IncomingElementModel, BubbleContentAdapter>() {
                    @Override
                    public BubbleContentAdapter invoke(BubbleContentAdapter bubbleContentAdapter, IncomingElementModel element) {
                        if (element != null) {
                            StatementScope scope = element.getElemScope();
                            if (isLive(scope)) {
                                bubbleContentAdapter.setAvatar(context.getResources().getDrawable(R.drawable.chat_channel));
                                bubbleContentAdapter.setTextStyle(new StyleConfig(16, Color.RED));
                                bubbleContentAdapter.setBackground(context.getResources().getDrawable(R.drawable.stars_back));
                            }
                        }
                        return bubbleContentAdapter;
                    }
                });

        incomingUIProvider.getCarouselUIProvider().setConfigure(new Function1<CarouselItemsAdapter, CarouselItemsAdapter>() {
            @Override
            public CarouselItemsAdapter invoke(CarouselItemsAdapter carouselItemsAdapter) {

                carouselItemsAdapter.setCardStyle(0F, 3F);
                carouselItemsAdapter.setOptionsTextStyle(new StyleConfig(null, Color.BLUE));
                return carouselItemsAdapter;
            }
        });


        incomingUIProvider.getCarouselUIProvider().setCustomize(new Function2<CarouselItemsAdapter, CarouselElementModel, CarouselItemsAdapter>() {
            @Override
            public CarouselItemsAdapter invoke(CarouselItemsAdapter carouselItemsAdapter, CarouselElementModel element) {

                List<MultiAnswerItem> elemCarouselItems = element != null ? element.getElemCarouselItems() : null;
                int size = elemCarouselItems != null ? elemCarouselItems.size() : 0;
                if (size >= 3) {
                    carouselItemsAdapter.setOptionsTextStyle(new StyleConfig(18, Color.RED, null));
                }
                return carouselItemsAdapter;
            }
        });

        OutgoingElementUIProvider outgoingUIProvider = uiProvider.getChatElementsUIProvider().getOutgoingUIProvider();

        outgoingUIProvider.setConfigure(new Function1<BubbleContentAdapter, BubbleContentAdapter>() {
            @Override
            public BubbleContentAdapter invoke(BubbleContentAdapter adapter) {
                adapter.setTextStyle(new StyleConfig(18, Color.DKGRAY, Typeface.SANS_SERIF));
                return adapter;
            }
        });

        outgoingUIProvider.setCustomize(new Function2<BubbleContentAdapter, OutgoingElementModel, BubbleContentAdapter>() {
            @Override
            public BubbleContentAdapter invoke(BubbleContentAdapter adapter, OutgoingElementModel element) {
                if (element != null && element.getElemContent().toLowerCase().contains("the")) {
                    adapter.setTimestampStyle(new TimestampStyle("E, HH:mm:ss", 11, Color.MAGENTA, null));
                    adapter.setTextStyle(new StyleConfig(null, Color.BLUE, Typeface.SERIF));
                    adapter.setBackground(null);
                }

                if (element != null) {
                    StatementScope scope = element.getElemScope();
                    if (isLive(scope)) {
                        adapter.setAvatar(context.getResources().getDrawable(R.drawable.avatar_foot));
                        adapter.setTextStyle(new StyleConfig(16, Color.BLUE));
                        adapter.setBackground(context.getResources().getDrawable(R.drawable.stars_back));
                    }
                }
                return adapter;
            }
        });

        return uiProvider;
    }
```

This class is the Base class for all UI providers.
It includes all the passible customization options, Configurable properties and the components UI providers to be configured.

General configurations:

`chatBackground` - set the background of the SDK (ConversationFragment)

`ChatUIFactory` - UI Factory of global chat components

`getUserInputViewHolder(view: View, inputController: UserInputViewHolder.UserInputController): ChatComponentViewHolder` - a function that created in order to enable the UserInputViewHolder override

The `ChatUIProvider` also includes ui providers: `botUiProvider`, `chatElementsUIProvider`

### botUiProvider

This provider currently contains the `feedbackUIProvider` thats allows the customization of the feedback components through the FeedbackFactory

### chatElementsUIProvider

Contains:
* `incomingUIProvider` - The Incoming elements provider
* `outgoingUIProvider` - The Outgoing elements provider
* `systemUIProvider` - The System elements provider

One can get those providers as presented at the following example:

```java
IncomingElementUIProvider incomingUIProvider = uiProvider.getChatElementsUIProvider().getIncomingUIProvider();
```

### BubbleContentAdapter

The chat elements implements an interface, called `BubbleContentAdapter`.
This interface includes all the available configurations for the chat elemet.
It controlles the Alignment of the element and its sub views, the content of the sub views, the icons, the text style and more.

There are few ways to configure the chat elements:

1. `setConfigure` method
2. `setCustomize` method

#### `setConfigure:`

This method is to be used without data dependancy.
Meanning, this method apply customizations on the `BubbleContentAdapter` without depandancy on the current Element data, code example:

```java
    incomingUIProvider
            .setConfigure(new Function1<BubbleContentAdapter, BubbleContentAdapter>() {
                @Override
                public BubbleContentAdapter invoke(BubbleContentAdapter bubbleContentAdapter) {
                    bubbleContentAdapter.setAvatar(context.getResources().getDrawable(R.drawable.mr_chatbot));

                    return bubbleContentAdapter;
                }
            });
```

Here we set the same avatar to all the incoming chat elemets.

#### `setCustomize:`

This method is to be used with data dependancy.
Meaning, this method apply customizations on the `BubbleContentAdapter`, with the knowledge of the chatElement data dependency on the current Element data called the `ElementModel`.
The `ElementModel` contains the next:

* `elemTimestamp` - the timestamp of the element
* `elemContent` - the content of the element
* `elemScope` - the scope

In addition, there are extantions for this interface:

* `OutgoingElementModel`
* `IncomingElementModel`
* `CarouselElementModel`

each contains specific components for the `elementModel`.

Code example:

```java
 incomingUIProvider
                .setCustomize(new Function2<BubbleContentAdapter, IncomingElementModel, BubbleContentAdapter>() {
                    @Override
                    public BubbleContentAdapter invoke(BubbleContentAdapter bubbleContentAdapter, IncomingElementModel element) {
                        if (element != null) {
                            StatementScope scope = element.getElemScope();
                            if (isLive(scope)) {
                                bubbleContentAdapter.setAvatar(context.getResources().getDrawable(R.drawable.chat_channel));
                                bubbleContentAdapter.setTextStyle(new StyleConfig(16, Color.RED));
                                bubbleContentAdapter.setBackground(context.getResources().getDrawable(R.drawable.stars_back));
                            }
                        }
                        return bubbleContentAdapter;
                    }
                });
```

Here we set specific design for incoming bubbles with `live` Scope.