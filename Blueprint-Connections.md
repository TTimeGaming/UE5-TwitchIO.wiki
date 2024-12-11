Now that you have prepared your Blueprint class, you can establish the initialization chain.

## Initialization Chain

To ensure that everything works as intended with TwitchIO, there are three distinct stages to the initialization chain:
- [Establishing EventSub Notifications](#establishing-eventsub-notifications)
- [Authenticating with Twitch](#authenticating-with-twitch)
- [Connecting to Twitch](#connecting-to-twitch)

These must be implemented in the order states above to ensure connection works as intended.

To terminate a connection with Twitch, see below:
- [Disconnecting from Twitch](#disconnecting-from-twitch)

Additionally, there are two further stages with regards to accessing Twitch's API:
- [Preparing Required Scopes](#preparing-required-scopes)
- [Accessing Twitch API](#accessing-twitch-api)

You can find some examples [here](./Blueprint-Examples) showing various methods of setting up your initialization chain.

## Establishing EventSub Notifications

The first step is to establish any EventSub notifications that you want to receive from Twitch. You can chain as many of these notifications as you want together.

> [!TIP]
> All the supported EventSub notifications can be found under the `TwitchIO > EventSub` category in the Blueprint Event Graph.

These notifications should execute following the creation of the TwitchWrapper (see **[Getting Started](./Home)**).

![Starting TwitchIO](./assets/begin_state.png "Starting TwitchIO")  

![Creating EventSub subscriptions](./assets/eventsub_notifications.png "Creating EventSub subscriptions")

All EventSub notifications have three event triggers: `OnReceived`, `OnEstablished`, and `OnFailed`. This allows you to ensure that connections are established correctly, as well as handle the incoming event itself.

Visit the [EventSub API](./API-EventSub) page for an extensive breakdown of all the supported EventSub notifications.

### Sidebar: EventSub Nodes Explained

All notification nodes are established as `Latent` nodes, meaning that the timing of their execution is determined by logic supplied by TwitchIO. Each node has their own Input and Output pins configured for their specific event information.

These nodes contain the following pins, present on every notification:

- **Input Pins**
    - **`Twitch`**  
      This variable will need to be linked to the Twitch Wrapper created in the [**Getting Started**](./Home) section.  
- **Output Pins**
    - **`On Received`**  
      This pin will be fired every time a notification is received from Twitch for this specific event. This pin can be used to establish a Custom Event for easy callback for the event.
    - **`On Established`**
      This pin will be fired if the notification is successfully connected with Twitch. This pin can be used to confirm successful setup.
    - **`On Failed`**
      This pin will be fired if the notification fails to connect with Twitch. This can be be used to highlight failed behavior.
    - **`Notification`**  
      This variable will output the received notification when an `On Received` event is fired.

## Authenticating with Twitch

Once the necessary EventSub notifications have been established, you can authenticate with Twitch. There are three provided methods of authenticating with Twitch that utilise differing scopes of access: `Authenticate Chat`, `Authenticate Events` and `Authenticate Both`.

For simple implementations that are only interacting with Twitch chat directly, you can use the minimal `AuthenticateChat` method. Further scopes will require use of either the `AuthenticateBoth` or the `AuthenciateEvents` method. See [here](./Authentication-Modes) for a more detailed breakdown of the different Authentication methods.

> [!CAUTION]
> If you are using **only** the `AuthenticateEvents` method, you will need to supply `true` to the `allowMessages` parameter, else nothing related to chat functionality will work (chat messages, commands, etc).

![Authenticating with Twitch](./assets/authentication.png "Authenticating with Twitch")

### Sidebar: Has Valid Authentication Tokens

An additional node that exists is the `HasValidAuthenticationTokens` method that returns whether a valid Chat and Event token is cached on the user's system. This node exists to allow users to bypass full authentication with Twitch and connect directly by using the cached tokens if they are deemed as valid based on the previously configured scopes.

## Connecting to Twitch

Once the authentication has completed, you can connect to Twitch. This should be invoked once authentication has been completed to ensure that all tokens are cached before attempting to connect to Twitch.

![Connecting to Twitch](./assets/connecting.png "Connecting to Twitch")

### Sidebar: Initialization Chain Order Explained

Due to the fact that the application needs to know the required scopes when obtaining the user access token, it is vital that the EventSub notifications are established **before** the user access token is obtained in the Authentication step. If the connection is established first, there may be scopes required by the notifications that have not been captured by the cached token, meaning the notifications will fail to connect or trigger correctly.

## Disconnecting from Twitch

The final step of your C++ class is to ensure that the connection to Twitch is removed by disconnecting once you have finished interacting with Twitch.

![Stopping TwitchIO](./assets/end_state.png "Stopping TwitchIO")  

![Disconnecting from Twitch](./assets/disconnecting.png "Disconnecting from Twitch")

## Preparing Required Scopes

In addition to listening for EventSub notifications, you can also use TwitchIO to access the Twitch API directly. However, certain API endpoints require additional scopes that may not be configured in the cached token, leading to failure of the endpoint.

To resolve this problem, you can use the `Add Additional Scopes` node prior to authenticating with Twitch to ensure that these scopes are included when completing the authentication.

![Adding Additional Scopes](./assets/additional_scopes.png "Adding Additional Scopes")

## Accessing Twitch API

Once connection has been established to Twitch, you can then access the various API endpoints.

![Accessing the API](./assets/accessing_api.png "Accessing the API")

Visit the [Twitch API](./API-Twitch) page for an extensive breakdown of all the supported API functions.

> [!TIP]
> All the supported API functions can be found under the `TwitchIO > API` category in the Blueprint Event Graph.
