> This article will help you apply the `End Live Chat Support` component and override/configure it. 

The **`Live Chat Bar`** presents the current live agent's name an avatar.
It also contains the End Chat button which ends the live chat.

## Disable The end chat support

The default state of the end live chat support component is `enabled`. In order to disable it, add `.disableEndLiveChatSupport()` at the current `ConversationSettings`.

## Customising the end chat support UI component

In order to override the default drawable of the agent, the app needs to add a drawable named "agent" to it's resources directory. 
This would override the SDK's drawable.

The live chat support component is a part of the **`Live Chat Bar`**.
Configuration and override of the `ChatBarCmpUiProvider()` is available.
For farther information, follow the next [link](https://github.com/bold360ai/GlobalDocs/wiki/AndroidChatCustomizations)