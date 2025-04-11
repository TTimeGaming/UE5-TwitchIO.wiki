Now that you have prepared your C++ class, you can establish the initialization chain.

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

## Establishing EventSub Notifications

The first step is to establish any EventSub notifications that you want to receive from Twitch. You can chain as many of these notifications as you want together.

These notifications should execute following the creation of the TwitchWrapper (see **[Getting Started](./Home)**).

```cpp
// MyTestActor.cpp
#include "MyTestActor.h"

AMyTestActor::AMyTestActor()
{
    Twitch = MakeShared<TwitchIO::FTwitchManager>();
}

void AMyTestActor::BeginPlay()
{
	Super::BeginPlay();
// vvv Add these 12x line here vvv
    Twitch->EventSub->OnChatMessage(
        TEXT("<ChannelName>"),
        [](const FChatMessageEvent& Event) -> void {
            // Triggered when a chat message is received into <ChannelName>'s chat
        },
        []() -> void {
            // Triggers ifn the connection is established
        },
        [](const FString& Error) -> void {
            // Triggers if the connection fails to establish
        }
    );
}

void AMyTestActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);
}
```

All EventSub notifications have three event triggers: `OnReceived`, `OnSubscriptionEstablished`, and `OnSubscriptionFailed`. This allows you to ensure that connections are established correctly, as well as handle the incoming event itself.

Visit the [EventSub API](./API-EventSub) page for an extensive breakdown of all the supported EventSub notifications.

## Authenticating with Twitch

Once the necessary EventSub notifications have been established, you can authenticate with Twitch. There are three provided methods of authenticating with Twitch that utilise differing scopes of access: `Authenticate Chat`, `Authenticate Events` and `Authenticate Both`.

For simple implementations that are only interacting with Twitch chat directly, you can use the minimal `AuthenticateChat` method. Further scopes will require use of either the `AuthenticateBoth` or the `AuthenciateEvents` method. See [here](./Authentication-Modes) for a more detailed breakdown of the different Authentication methods.

> [!CAUTION]
> If you are using **only** the `AuthenticateEvents` method, you will need to supply `true` to the `allowMessages` parameter, else nothing related to chat functionality will work (chat messages, commands, etc).

```cpp
// MyTestActor.cpp
#include "MyTestActor.h"

AMyTestActor::AMyTestActor()
{
    Twitch = MakeShared<TwitchIO::FTwitchManager>();
}

void AMyTestActor::BeginPlay()
{
	Super::BeginPlay();
    Twitch->EventSub->OnChatMessage(
        TEXT("<ChannelName>"),
        [](const FChatMessageEvent& Event) -> void {
            // Triggered when a chat message is received into <ChannelName>'s chat
        },
        []() -> void {
            // Triggers ifn the connection is established
        },
        [](const FString& Error) -> void {
            // Triggers if the connection fails to establish
        }
    );
// vvv Add these 8x lines here vvv
    Twitch->AuthenticateChat(
        []() -> void {
            // Triggered if the chat token is successfully authenticated with Twitch
        },
        [](const FString& Error) -> void {
            // Triggered if the chat token is not authenticated with Token
        }
    );
}

void AMyTestActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);
}
```

### Sidebar: Has Valid Authentication Tokens

An additional tool that exists in the `TwitchManager` class is the `HasValidAuthenticationTokens` method that returns whether a valid Chat and Event token is cached on the user's system. This method exists to allow users to bypass full authentication with Twitch and connect directly by using the cached tokens if they are deemed as valid based on the previously configured scopes.

## Connecting to Twitch

Once the authentication has completed, you can connect to Twitch. This should be invoked once authentication has been completed to ensure that all tokens are cached before attempting to connect to Twitch.

In the below example, the `ChatterData` supplied in the `Connect` callback is used to send a welcome message to Twitch once connected.

> [!WARNING]
> In the below example, only Chat is authenticated. As such, the `BroadcasterData` supplied in the `Connect` callback will not contain any information, and we must utilise both the `ChatterData` and `ChatSender::Chatter` to send our message.

```cpp
// MyTestActor.cpp
#include "MyTestActor.h"

AMyTestActor::AMyTestActor()
{
    Twitch = MakeShared<TwitchIO::FTwitchManager>();
}

void AMyTestActor::BeginPlay()
{
	Super::BeginPlay();
    Twitch->EventSub->OnChatMessage(
        TEXT("<ChannelName>"),
        [](const FChatMessageEvent& Event) -> void {
            // Triggered when a chat message is received into <ChannelName>'s chat
        },
        []() -> void {
            // Triggers ifn the connection is established
        },
        [](const FString& Error) -> void {
            // Triggers if the connection fails to establish
        }
    );
    Twitch->AuthenticateChat(
// vvv Amend this line here vvv
        [WeakTwitch = TWeakPtr<TwitchIO::FTwitchManager>(Twitch)]() -> void {
            // Triggered if the chat token is successfully authenticated with Twitch
// vvv Add these 24x lines here vvv
            const TSharedPtr<TwitchIO::FTwitchManager> Twitch = WeakTwitch.Pin();
            Twitch->Connect(
                [WeakTwitch](const FBroadcasterData& Broadcaster, const FChatterData& Chatter) -> {
                    // Triggered if connection to Twitch succeeds
                    const TSharedPtr<TwitchIO::FTwitchManager> Twitch = WeakTwitch.Pin();
                    Twitch->API->Chat->SendChatMessage(
                        TwitchIO::EChatSender::Chatter, Chatter.id, TEXT("Hello from Unreal!"),
                        [](const FSendChatMessageResult& Result) -> void {
                            // Triggered if a chat message is sent to chat
                        },
                        [](const FString& Error) -> void {
                            // Triggered if a chat message fails to send to Twitch
                        }
                    );
                },
                [](const FString& Error) -> {
                    // Triggered if connection to Twitch fails
                }
            );
        },
        [](const FString& Error) -> void {
            // Triggered if the chat token is not authenticated with Token
        }
    );
}

void AMyTestActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);
}
```

> [!TIP]
> **Why are we using `TWeakPtr`'s?**
> There is a known memory leak when using sending Shared Pointers into lambda callback functions. To avoid this problem, we send a Weak Pointer to the Shared Pointer into the lambda callback and then re-access the Shared Pointer once inside the lambda callback.

### Sidebar: Initialization Chain Order Explained

Due to the fact that the application needs to know the required scopes when obtaining the user access token, it is vital that the EventSub notifications are established **before** the user access token is obtained in the Authentication step. If the connection is established first, there may be scopes required by the notifications that have not been captured by the cached token, meaning the notifications will fail to connect or trigger correctly.

## Disconnecting from Twitch

The final step of your C++ class is to ensure that the connection to Twitch is removed by disconnecting once you have finished interacting with Twitch.

```cpp
// MyTestActor.cpp
#include "MyTestActor.h"

AMyTestActor::AMyTestActor()
{
    Twitch = MakeShared<TwitchIO::FTwitchManager>();
}

void AMyTestActor::BeginPlay()
{
	Super::BeginPlay();
    Twitch->EventSub->OnChatMessage(
        TEXT("<ChannelName>"),
        [](const FChatMessageEvent& Event) -> void {
            // Triggered when a chat message is received into <ChannelName>'s chat
        },
        []() -> void {
            // Triggers ifn the connection is established
        },
        [](const FString& Error) -> void {
            // Triggers if the connection fails to establish
        }
    );
    Twitch->AuthenticateChat(
        []() -> void {
            // Triggered if the chat token is successfully authenticated with Twitch
            Twitch->Connect(
                [](const FBroadcasterData& Broadcaster, const FChatterData& Chatter) -> {
                    // Triggered if connection to Twitch succeeds
                },
                [](const FString& Error) -> {
                    // Triggered if connection to Twitch fails
                }
            );
        },
        [](const FString& Error) -> void {
            // Triggered if the chat token is not authenticated with Token
        }
    );
}

void AMyTestActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);

// vvv Add these 2x lines here vvv
    Twitch->Disconnect();
    Twitch = nullptr;
}
```

> [!NOTE]
> `Twitch` is assigned to `nullptr` as the final line of the code to ensure that the SharedPtr reference is garbage collected.

## Preparing Required Scopes

In addition to listening for EventSub notifications, you can also use TwitchIO to access the Twitch API directly. However, certain API endpoints require additional scopes that may not be configured in the cached token, leading to failure of the endpoint.

To resolve this problem, you can use the `Add Additional Scopes` method prior to authenticating with Twitch to ensure that these scopes are included when completing the authentication.

```cpp
// MyTestActor.cpp
#include "MyTestActor.h"

AMyTestActor::AMyTestActor()
{
    Twitch = MakeShared<TwitchIO::FTwitchManager>();
}

void AMyTestActor::BeginPlay()
{
	Super::BeginPlay();
    Twitch->EventSub->OnChatMessage(
        TEXT("<ChannelName>"),
        [](const FChatMessageEvent& Event) -> void {
            // Triggered when a chat message is received into <ChannelName>'s chat
        },
        []() -> void {
            // Triggers ifn the connection is established
        },
        [](const FString& Error) -> void {
            // Triggers if the connection fails to establish
        }
    );
// vvv Add the below line vvv
    Twitch->API->AddScope(TwitchIO::EScope::Announcements);
    Twitch->AuthenticateChat(
        []() -> void {
            // Triggered if the chat token is successfully authenticated with Twitch
            Twitch->Connect(
                [](const FBroadcasterData& Broadcaster, const FChatterData& Chatter) -> {
                    // Triggered if connection to Twitch succeeds
                },
                [](const FString& Error) -> {
                    // Triggered if connection to Twitch fails
                }
            );
        },
        [](const FString& Error) -> void {
            // Triggered if the chat token is not authenticated with Token
        }
    );
}

void AMyTestActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);

    Twitch->Disconnect();
    Twitch = nullptr;
}
```

## Accessing Twitch API

Once connection has been established to Twitch, you can then access the various API endpoints.

Visit the [Twitch API](./API-Twitch) page for an extensive breakdown of all the supported API functions.
