Please review the below guidance regarding the Authentication modes. The flowchart at the end provides a simplified breakdown of what mode(s) are required.

## Authenticate Chat

If you are creating an application that simply listens for, and sends, chat mesasges, you can use the `Authenciate Chat` function. This will allow you to listen for the **Chat Message** and **Chat Command** subscriptions. Additionally, you will be able to send messages to chat using the **Send Chat Message** API function.

## Authenticate Both or Authenticate Events

If you are creating an application that needs to listen for **any** other EventSub subscription outside of chat (Follows, Subscriptions, Raids, etc), you will need to use either the `Authenciate Both` or `Authenticate Events` function. Whether you need to use separated functions will depend on:  
- If you intend on interacting with chat, and
- Who you intend on sending chat messages as

If you do not intend on interacting with chat at all, you can use the `Authenticate Events` function and continue as planned.  
If you do intend on interacting with chat, the final decision is whether you intend on using a separate account for sending chat messages. An example of this would be an instance where you want to be able to send chat messages as a bot account, but you need to register for other subscriptions with the broadcaster account. If you are only going to send messages as the broadcaster, use the `Authenticate Both` function to only trigger one authentication. If you want to use a bot account, you will need to use both the `Authenciate Chat` and `Authenticate Events` funtions separately.

### Allow Messages

The `Authenticate Events` function has an additional parameter called `allowMessages`. If you want to be able to send chat messages **as the broadcaster**, you **must** enable this toggle to do so. Not doing so will fail to send chat messages to Twitch.

## Authentication Flowchart

```mermaid
graph TD;
    A{{Interacting with Chat?}}
    B[[**Authenticate Events**<br>Allow Messages: false]]
    C{{Only Chat Required?}}
    D[[**Authenticate Chat**]]
    E{{"Seperate Chat Account (e.g. Bot Account)?"}}
    F[[**Authenticate Both**]]
    G[[**Authenticate Chat**]]
    H{{"Allow Broadcaster to Send Messages?"}}
    I[[**Authenticate Events**<br>Allow Messages: true]]
    J[[**Authenticate Events**<br>Allow Messages: false]]

    A-->|Yes| C
    A-->|No| B
    C-->|Yes| D
    C-->|No| E
    E-->|No| F
    E-->|Yes| G
    G-->H
    H-->|Yes| I
    H-->|No| J
```
