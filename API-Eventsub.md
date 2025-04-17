## Contents

- **[Stream Events](#stream-events)**
    - [Stream Online](#stream-online)
    - [Stream Offline](#stream-offline)
- **[Chat Events](#chat-events)**
    - [Chat Message](#chat-message)
    - [Chat Command](#chat-command)
    - [Whisper Message](#whisper-message)
- **[Subscription Events](#subscription-events)**
    - [Subscription New](#subscription-new)
    - [Subscription Gifted](#subscription-gifted)
    - [Subscription Renewal](#subscription-renewal)
- **[Raids Events](#raid-events)**
    - [Raid Created](#raid-created)
    - [Raid Received](#raid-received)
- **[Shoutout Events](#shoutout-events)**
    - [Shoutout Created](#shoutout-created)
    - [Shoutout Received](#shoutout-received)
- **[Channel Points Events](#channel-points-events)**
    - [Channel Points Automatic](#channel-points-automatic)
    - [Channel Points Custom](#channel-points-custom)
- **[Poll Events](#poll-events)**
    - [Poll Begin](#poll-begin)
    - [Poll Progress](#poll-progress)
    - [Poll End](#poll-end)
- **[Goal Events](#goal-events)**
    - [Goal Begin](#goal-begin)
    - [Goal Progress](#goal-progress)
    - [Goal End](#goal-end)
- **[Prediction Events](#prediction-events)**
    - [Prediction Begin](#prediction-begin)
    - [Prediction Progress](#prediction-progress)
    - [Prediction Lock](#prediction-lock)
    - [Prediction End](#prediction-end)
- **[Hype Train Events](#hype-train-events)**
    - [Hype Train Begin](#hype-train-begin)
    - [Hype Train Progress](#hype-train-progress)
    - [Hype Train End](#hype-train-end)
- **[Charity Campaign Events](#charity-campaign-events)**
    - [Charity Campaign Begin](#charity-campaign-begin)
    - [Charity Campaign Progress](#charity-campaign-progress)
    - [Charity Campaign Donate](#charity-campaign-donate)
    - [Charity Campaign End](#charity-campaign-end)
- **[Privilege Events](#privilege-events)**
    - [VIP Add](#vip-add)
    - [VIP Remove](#vip-remove)
    - [Moderator Add](#moderator-add)
    - [Moderator Remove](#moderator-remove)
- **[Other Events](#other-events)**
    - [Follow](#follow)
    - [Cheer Bits](#cheer-bits)
    - [Channel Bits Use](#channel-bits-use)

## Stream Events

### Stream Online
![Node](./assets/events/stream_online.png "Node")
```cpp
Twitch->EventSub->OnStreamOnline(
    const TFunction<void(const FStreamOnlineEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| started_at             | FString |

### Stream Offline
![Node](./assets/events/stream_offline.png "Node")
```cpp
Twitch->EventSub->OnStreamOffline(
    const TFunction<void(const FStreamOfflineEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

## Chat Events

### Chat Message
![Node](./assets/events/chat_message.png "Node")
```cpp
Twitch->EventSub->OnChatMessage(
    const FString& ChannelName,
    const TFunction<void(const FChatMessageEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter   | Type    | Example Value |
| ----------- | ------- | ------------- |
| ChannelName | FString | "TTimeGaming_" |

**Notification Data**
| Argument                        | Type       |
| ------------------------------- | ---------- |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| chatter_user_id                 | FString    |
| chatter_user_name               | FString    |
| chatter_user_login              | FString    |
| message_id                      | FString    |
| message                         | *object*   |
| &emsp;text                      | FString    |
| &emsp;fragments                 | *object[]* |
| &emsp;&emsp;type                | FString    |
| &emsp;&emsp;text                | FString    |
| &emsp;&emsp;cheermote           | *object*   |
| &emsp;&emsp;&emsp;prefix        | FString    |
| &emsp;&emsp;&emsp;bits          | int        |
| &emsp;&emsp;&emsp;tier          | int        |
| &emsp;&emsp;emote               | *object*   |
| &emsp;&emsp;&emsp;id            | FString    |
| &emsp;&emsp;&emsp;emote_set_id  | FString    |
| &emsp;&emsp;&emsp;owner_id      | FString    |
| &emsp;&emsp;&emsp;format        | FString[]  |
| &emsp;&emsp;mention             | *object*   |
| &emsp;&emsp;&emsp;user_id       | FString    |
| &emsp;&emsp;&emsp;user_login    | FString    |
| &emsp;&emsp;&emsp;user_name     | FString    |
| color                           | FString    |
| badges                          | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| message_type                    | FString    |
| cheer                           | *object*   |
| &emsp;bits                      | int        |
| reply                           | *object*   |
| &emsp;parent_message_id         | FString    |
| &emsp;parent_message_body       | FString    |
| &emsp;parent_user_id            | FString    |
| &emsp;parent_user_login         | FString    |
| &emsp;parent_user_name          | FString    |
| &emsp;thread_message_id         | FString    |
| &emsp;thread_user_id            | FString    |
| &emsp;thread_user_login         | FString    |
| &emsp;thread_user_name          | FString    |
| channel_points_custom_reward_id | FString    |
| source_broadcaster_user_id      | FString    |
| source_broadcaster_user_name    | FString    |
| source_broadcaster_user_login   | FString    |
| source_message_id               | FString    |
| source_badges                   | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| is_source_only                  | bool       |

### Chat Command
![Node](./assets/events/chat_command.png "Node")
```cpp
Twitch->EventSub->OnChatCommand(
    const FString& ChannelName,
    const TFunction<void(const FChatCommandEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter   | Type    | Example Value |
| ----------- | ------- | ------------- |
| ChannelName | FString | "TTimeGaming_" |

**Notification Data**
| Argument                        | Type       |
| ------------------------------- | ---------- |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| chatter_user_id                 | FString    |
| chatter_user_name               | FString    |
| chatter_user_login              | FString    |
| message_id                      | FString    |
| command                         | *object*   |
| &emsp;name                      | FString    |
| &emsp;arguments                 | FString[]  |
| &emsp;argumentsString           | FString    |
| message                         | *object*   |
| &emsp;text                      | FString    |
| &emsp;fragments                 | *object[]* |
| &emsp;&emsp;type                | FString    |
| &emsp;&emsp;text                | FString    |
| &emsp;&emsp;cheermote           | *object*   |
| &emsp;&emsp;&emsp;prefix        | FString    |
| &emsp;&emsp;&emsp;bits          | int        |
| &emsp;&emsp;&emsp;tier          | int        |
| &emsp;&emsp;emote               | *object*   |
| &emsp;&emsp;&emsp;id            | FString    |
| &emsp;&emsp;&emsp;emote_set_id  | FString    |
| &emsp;&emsp;&emsp;owner_id      | FString    |
| &emsp;&emsp;&emsp;format        | FString[]  |
| &emsp;&emsp;mention             | *object*   |
| &emsp;&emsp;&emsp;user_id       | FString    |
| &emsp;&emsp;&emsp;user_login    | FString    |
| &emsp;&emsp;&emsp;user_name     | FString    |
| color                           | FString    |
| badges                          | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| message_type                    | FString    |
| cheer                           | *object*   |
| &emsp;bits                      | int        |
| reply                           | *object*   |
| &emsp;parent_message_id         | FString    |
| &emsp;parent_message_body       | FString    |
| &emsp;parent_user_id            | FString    |
| &emsp;parent_user_login         | FString    |
| &emsp;parent_user_name          | FString    |
| &emsp;thread_message_id         | FString    |
| &emsp;thread_user_id            | FString    |
| &emsp;thread_user_login         | FString    |
| &emsp;thread_user_name          | FString    |
| channel_points_custom_reward_id | FString    |
| source_broadcaster_user_id      | FString    |
| source_broadcaster_user_name    | FString    |
| source_broadcaster_user_login   | FString    |
| source_message_id               | FString    |
| source_badges                   | *object[]* |
| &emsp;set_id                    | FString    |
| &emsp;id                        | FString    |
| &emsp;info                      | FString    |
| is_source_only                  | bool       |

### Whisper Message
![Node](./assets/events/whisper_message.png "Node")
```cpp
Twitch->EventSub->OnWhisperMessage(
    const TFunction<void(const FWhisperMessageEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument        | Type     |
| --------------- | -------- |
| from_user_id    | FString  |
| from_user_name  | FString  |
| from_user_login | FString  |
| to_user_id      | FString  |
| to_user_name    | FString  |
| to_user_login   | FString  |
| whisper_id      | FString  |
| whisper         | *object* |
| &emsp;text      | FString  |

## Subscription Events

### Subscription New
![Node](./assets/events/subscription_new.png "Node")
```cpp
Twitch->EventSub->OnSubscriptionNew(
    const TFunction<void(const FSubscriptionNewEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| tier                   | FString |
| is_gift                | bool    |

### Subscription Gifted
![Node](./assets/events/subscription_gifted.png "Node")
```cpp
Twitch->EventSub->OnSubscriptionGifted(
    const TFunction<void(const FSubscriptionGiftedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| tier                   | FString |
| total                  | int     |
| cumulative_total       | int     |
| is_anonymous           | bool    |

### Subscription Renewal
![Node](./assets/events/subscription_renewal.png "Node")
```cpp
Twitch->EventSub->OnSubscriptionRenewal(
    const TFunction<void(const FSubscriptionRenewalEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type       |
| ---------------------- | ---------- |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| tier                   | FString    |
| message                | *object*   |
| &emsp;text             | FString    |
| &emsp;emotes           | *object[]* |
| &emsp;&emsp;begin      | int        |
| &emsp;&emsp;end        | int        |
| &emsp;&emsp;id         | FString    |
| cumulative_months      | int        |
| streak_months          | int        |
| duration_months        | int        |

## Raid Events

### Raid Created
![Node](./assets/events/raid_created.png "Node")
```cpp
Twitch->EventSub->OnRaidCreated(
    const TFunction<void(const FRaidCreatedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                    | Type    |
| --------------------------- | ------- |
| from_broadcaster_user_id    | FString |
| from_broadcaster_user_name  | FString |
| from_broadcaster_user_login | FString |
| to_broadcaster_user_id      | FString |
| to_broadcaster_user_name    | FString |
| to_broadcaster_user_login   | FString |
| viewers                     | int     |

### Raid Received
![Node](./assets/events/raid_received.png "Node")
```cpp
Twitch->EventSub->OnRaidReceived(
    const TFunction<void(const FRaidReceivedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                    | Type    |
| --------------------------- | ------- |
| from_broadcaster_user_id    | FString |
| from_broadcaster_user_name  | FString |
| from_broadcaster_user_login | FString |
| to_broadcaster_user_id      | FString |
| to_broadcaster_user_name    | FString |
| to_broadcaster_user_login   | FString |
| viewers                     | int     |

## Shoutout Events

### Shoutout Created
![Node](./assets/events/shoutout_created.png "Node")
```cpp
Twitch->EventSub->OnShoutoutCreated(
    const TFunction<void(const FShoutoutCreatedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                         | Type    |
| -------------------------------- | ------- |
| broadcaster_user_id              | FString |
| broadcaster_user_name            | FString |
| broadcaster_user_login           | FString |
| to_broadcaster_user_id           | FString |
| to_broadcaster_user_name         | FString |
| to_broadcaster_user_login        | FString |
| moderator_broadcaster_user_id    | FString |
| moderator_broadcaster_user_name  | FString |
| moderator_broadcaster_user_login | FString |
| viewer_count                     | int     |
| started_at                       | FString |
| cooldown_ends_at                 | FString |
| target_cooldown_ends_at          | FString |

### Shoutout Received
![Node](./assets/events/shoutout_received.png "Node")
```cpp
Twitch->EventSub->OnShoutoutReceived(
    const TFunction<void(const FShoutoutReceivedEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                    | Type    |
| --------------------------- | ------- |
| broadcaster_user_id         | FString |
| broadcaster_user_name       | FString |
| broadcaster_user_login      | FString |
| from_broadcaster_user_id    | FString |
| from_broadcaster_user_name  | FString |
| from_broadcaster_user_login | FString |
| viewer_count                | int     |
| started_at                  | FString |

## Channel Points Events

### Channel Points Automatic
![Node](./assets/events/channel_points_automatic.png "Node")
```cpp
Twitch->EventSub->OnChannelPointsAutomatic(
    const TFunction<void(const FChannelPointsAutomaticEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type       |
| ---------------------- | ---------- |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| id                     | FString    |
| reward                 | *object*   |
| &emsp;type             | FString    |
| &emsp;cost             | int        |
| &emsp;unlocked_emote   | *object*   |
| &emsp;&emsp;id         | FString    |
| &emsp;&emsp;name       | FString    |
| message                | *object*   |
| &emsp;text             | FString    |
| &emsp;emotes           | *object[]* |
| &emsp;&emsp;begin      | int        |
| &emsp;&emsp;end        | int        |
| &emsp;&emsp;id         | FString    |
| user_input             | FString    |
| redeemed_at            | FString    |

### Channel Points Custom
![Node](./assets/events/channel_points_custom.png "Node")
```cpp
Twitch->EventSub->OnChannelPointsCustom(
    const TFunction<void(const FChannelPointsCustomEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type       |
| ---------------------- | ---------- |
| id                     | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| user_id                | FString    |
| user_name              | FString    |
| user_login             | FString    |
| user_input             | FString    |
| status                 | FString    |
| reward                 | *object*   |
| &emsp;id               | FString    |
| &emsp;title            | FString    |
| &emsp;cost             | int        |
| &emsp;prompt           | FString    |
| redeemed_at            | FString    |

## Poll Events

### Poll Begin
![Node](./assets/events/poll_begin.png "Node")
```cpp
Twitch->EventSub->OnPollBegin(
    const TFunction<void(const FPollBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                   | Type       |
| -------------------------- | ---------- |
| id                         | FString    |
| broadcaster_user_id        | FString    |
| broadcaster_user_name      | FString    |
| broadcaster_user_login     | FString    |
| title                      | FString    |
| choices                    | *object[]* |
| &emsp;id                   | FString    |
| &emsp;title                | FString    |
| &emsp;channel_points_votes | int        |
| &emsp;votes                | int        |
| channel_points_voting      | *object*   |
| &emsp;is_enabled           | bool       |
| &emsp;amount_per_vote      | int        |
| started_at                 | FString    |
| ends_at                    | FString    |

### Poll Progress
![Node](./assets/events/poll_progress.png "Node")
```cpp
Twitch->EventSub->OnPollProgress(
    const TFunction<void(const FPollProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                   | Type       |
| -------------------------- | ---------- |
| id                         | FString    |
| broadcaster_user_id        | FString    |
| broadcaster_user_name      | FString    |
| broadcaster_user_login     | FString    |
| title                      | FString    |
| choices                    | *object[]* |
| &emsp;id                   | FString    |
| &emsp;title                | FString    |
| &emsp;channel_points_votes | int        |
| &emsp;votes                | int        |
| channel_points_voting      | *object*   |
| &emsp;is_enabled           | bool       |
| &emsp;amount_per_vote      | int        |
| started_at                 | FString    |
| ends_at                    | FString    |

### Poll End
![Node](./assets/events/poll_end.png "Node")
```cpp
Twitch->EventSub->OnPollEnd(
    const TFunction<void(const FPollEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                   | Type       |
| -------------------------- | ---------- |
| id                         | FString    |
| broadcaster_user_id        | FString    |
| broadcaster_user_name      | FString    |
| broadcaster_user_login     | FString    |
| title                      | FString    |
| choices                    | *object[]* |
| &emsp;id                   | FString    |
| &emsp;title                | FString    |
| &emsp;channel_points_votes | int        |
| &emsp;votes                | int        |
| channel_points_voting      | *object*   |
| &emsp;is_enabled           | bool       |
| &emsp;amount_per_vote      | int        |
| status                     | FString    |
| started_at                 | FString    |
| ended_at                   | FString    |

## Goal Events

### Goal Begin
![Node](./assets/events/goal_begin.png "Node")
```cpp
Twitch->EventSub->OnGoalBegin(
    const TFunction<void(const FGoalBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| description            | FString |
| current_amount         | int     |
| target_amount          | int     |
| started_at             | FString |

### Goal Progress
![Node](./assets/events/goal_progress.png "Node")
```cpp
Twitch->EventSub->OnGoalProgress(
    const TFunction<void(const FGoalProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| description            | FString |
| current_amount         | int     |
| target_amount          | int     |
| started_at             | FString |

### Goal End
![Node](./assets/events/goal_end.png "Node")
```cpp
Twitch->EventSub->OnGoalEnd(
    const TFunction<void(const FGoalEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| id                     | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| type                   | FString |
| description            | FString |
| current_amount         | int     |
| target_amount          | int     |
| is_achieved            | bool    |
| started_at             | FString |
| ended_at               | FString |

## Prediction Events

### Prediction Begin
![Node](./assets/events/prediction_begin.png "Node")
```cpp
Twitch->EventSub->OnPredictionBegin(
    const TFunction<void(const FPredictionBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_used | int        |
| started_at                      | FString    |
| locks_at                        | FString    |

### Prediction Progress
![Node](./assets/events/prediction_progress.png "Node")
```cpp
Twitch->EventSub->OnPredictionProgress(
    const TFunction<void(const FPredictionProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_used | int        |
| started_at                      | FString    |
| locks_at                        | FString    |

### Prediction Lock
![Node](./assets/events/prediction_lock.png "Node")
```cpp
Twitch->EventSub->OnPredictionLock(
    const TFunction<void(const FPredictionLockEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_used | int        |
| started_at                      | FString    |
| locked_at                       | FString    |

### Prediction End
![Node](./assets/events/prediction_end.png "Node")
```cpp
Twitch->EventSub->OnPredictionEnd(
    const TFunction<void(const FPredictionEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument                        | Type       |
| ------------------------------- | ---------- |
| id                              | FString    |
| broadcaster_user_id             | FString    |
| broadcaster_user_name           | FString    |
| broadcaster_user_login          | FString    |
| title                           | FString    |
| winning_outcome_id              | FString    |
| outcomes                        | *object[]* |
| &emsp;id                        | FString    |
| &emsp;title                     | FString    |
| &emsp;color                     | FString    |
| &emsp;users                     | int        |
| &emsp;channel_points            | int        |
| &emsp;top_predictors            | *object[]* |
| &emsp;&emsp;user_id             | FString    |
| &emsp;&emsp;user_name           | FString    |
| &emsp;&emsp;user_login          | FString    |
| &emsp;&emsp;channel_points_won  | int        |
| &emsp;&emsp;channel_points_used | int        |
| status                          | FString    |
| started_at                      | FString    |
| ended_at                        | FString    |

## Hype Train Events

### Hype Train Begin
![Node](./assets/events/hype_train_begin.png "Node")
```cpp
Twitch->EventSub->OnHypeTrainBegin(
    const TFunction<void(const FHypeTrainBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type       |
| ---------------------- | ---------- |
| id                     | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| total                  | int        |
| progress               | int        |
| goal                   | int        |
| top_contributions      | *object[]* |
| &emsp;user_id          | FString    |
| &emsp;user_name        | FString    |
| &emsp;user_login       | FString    |
| &emsp;type             | FString    |
| &emsp;total            | int        |
| last_contribution      | *object*   |
| &emsp;user_id          | FString    |
| &emsp;user_name        | FString    |
| &emsp;user_login       | FString    |
| &emsp;type             | FString    |
| &emsp;total            | int        |
| level                  | int        |
| started_at             | FString    |
| expires_at             | FString    |

### Hype Train Progress
![Node](./assets/events/hype_train_progress.png "Node")
```cpp
Twitch->EventSub->OnHypeTrainProgress(
    const TFunction<void(const FHypeTrainProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type       |
| ---------------------- | ---------- |
| id                     | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| total                  | int        |
| progress               | int        |
| goal                   | int        |
| top_contributions      | *object[]* |
| &emsp;user_id          | FString    |
| &emsp;user_name        | FString    |
| &emsp;user_login       | FString    |
| &emsp;type             | FString    |
| &emsp;total            | int        |
| last_contribution      | *object*   |
| &emsp;user_id          | FString    |
| &emsp;user_name        | FString    |
| &emsp;user_login       | FString    |
| &emsp;type             | FString    |
| &emsp;total            | int        |
| level                  | int        |
| started_at             | FString    |
| expires_at             | FString    |

### Hype Train End
![Node](./assets/events/hype_train_end.png "Node")
```cpp
Twitch->EventSub->OnHypeTrainEnd(
    const TFunction<void(const FHypeTrainEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type       |
| ---------------------- | ---------- |
| id                     | FString    |
| broadcaster_user_id    | FString    |
| broadcaster_user_name  | FString    |
| broadcaster_user_login | FString    |
| total                  | int        |
| top_contributions      | *object[]* |
| &emsp;user_id          | FString    |
| &emsp;user_name        | FString    |
| &emsp;user_login       | FString    |
| &emsp;type             | FString    |
| &emsp;total            | int        |
| level                  | int        |
| started_at             | FString    |
| ended_at               | FString    |
| cooldown_ends_at       | FString    |

## Charity Campaign Events

### Charity Campaign Begin
![Node](./assets/events/charity_campaign_begin.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignBegin(
    const TFunction<void(const FCharityCampaignBeginEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| started_at             | FString  |

### Charity Campaign Progress
![Node](./assets/events/charity_campaign_progress.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignProgress(
    const TFunction<void(const FCharityCampaignProgressEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |

### Charity Campaign Donate
![Node](./assets/events/charity_campaign_donate.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignDonate(
    const TFunction<void(const FCharityCampaignDonateEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |

### Charity Campaign End
![Node](./assets/events/charity_campaign_end.png "Node")
```cpp
Twitch->EventSub->OnCharityCampaignEnd(
    const TFunction<void(const FCharityCampaignEndEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type     |
| ---------------------- | -------- |
| id                     | FString  |
| broadcaster_user_id    | FString  |
| broadcaster_user_name  | FString  |
| broadcaster_user_login | FString  |
| charity_name           | FString  |
| charity_description    | FString  |
| charity_logo           | FString  |
| charity_website        | FString  |
| current_amount         | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| target_amount          | *object* |
| value                  | int      |
| decimal_places         | int      |
| currency               | FString  |
| stopped_at             | FString  |

## Privilege Events

### VIP Add
![Node](./assets/events/vip_add.png "Node")
```cpp
Twitch->EventSub->OnVipAdd(
    const TFunction<void(const FVipAddEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

### VIP Remove
![Node](./assets/events/vip_remove.png "Node")
```cpp
Twitch->EventSub->OnVipRemove(
    const TFunction<void(const FVipRemoveEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

### Moderator Add
![Node](./assets/events/moderator_add.png "Node")
```cpp
Twitch->EventSub->OnModeratorAdd(
    const TFunction<void(const FModeratorAddEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

### Moderator Remove
![Node](./assets/events/moderator_remove.png "Node")
```cpp
Twitch->EventSub->OnModeratorRemove(
    const TFunction<void(const FModeratorRemoveEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |

## Other Events

### Follow
![Node](./assets/events/follow.png "Node")
```cpp
Twitch->EventSub->OnFollow(
    const TFunction<void(const FFollowEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| followed_at            | FString |

### Cheer Bits
![Node](./assets/events/cheer_bits.png "Node")
```cpp
Twitch->EventSub->OnCheerBits(
    const TFunction<void(const FCheerBitsEvent& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| message                | FString |
| bits                   | int     |
| is_anonymous           | bool    |

### Channel Bits Use
![Node](./assets/events/channel_bits_use.png "Node")
```cpp
Twitch->EventSub->OnChannelBitsUse(
    const TFunction<void(const FChannelBitsUse& Notification)>& OnReceived,
    const TFunction<void()>& OnEstablished,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**Notification Data**
| Argument               | Type    |
| ---------------------- | ------- |
| broadcaster_user_id    | FString |
| broadcaster_user_name  | FString |
| broadcaster_user_login | FString |
| user_id                | FString |
| user_name              | FString |
| user_login             | FString |
| bits                   | int     |
| type                   | FString |
| message                | *object[]* |
| text                   | FString |
| fragments              | *object[]* |
| text                   | FString |
| type                   | FString |
| emote                  | *object* |
| id                     | FString |
| emote_set_id           | FString |
| owner_id               | FString |
| format                 | FString[] |
| cheermote              | *object* |
| prefix                 | FString |
| bits                   | int     |
| tier                   | int     |
| power_up               | *object* |
| type                   | FString |
| emote                  | *object* |
| id                     | FString |
| name                   | FString |
| message_effect_id      | FString |