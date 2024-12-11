## Contents

- **[Chat](#chat)**
    - [Send Chat Message](#send-chat-message)
    - [Send Chat Announcement](#send-chat-announcement)
    - [Send Shoutout](#send-shoutout)
- **[Raids](#raids)**
    - [Start Raid](#start-raid)
- **[Users](#users)**
    - [Get Users](#get-users)
    - [Get Broadcaster](#get-broadcaster)
    - [Get Chatter](#get-chatter)

## Chat

### Send Chat Message
**Additional Scopes Required:** None  
*Sends a chat message to the provided channel ID.*

![Node](./assets/api/send_chat_message.png "Node")
```cpp
Twitch->API->Chat->SendChatMessage(
    const EChatSender& Sender,
    const FString& ChannelID,
    const FString& Message,
    const TFunction<void(const FSendChatMessageResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter | Type        | Example Value            |
| --------- | ----------- | ------------------------ |
| Sender    | EChatSender | EChatSender::Broadcaster |
| ChannelID | FString     | "12345678"               |
| Message   | FString     | "Hi from TwitchIO!"      |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#send-chat-message)**
| Argument      | Type     |
| ------------- | -------- |
| message_id    | FString  |
| is_sent       | bool     |
| drop_reason   | *object* |
| &emsp;code    | FString  |
| &emsp;message | FString  |

### Send Chat Announcement
**Additional Scopes Required:** Announcements  
*Sends an announcement into the broadcaster's chat.*

![Node](./assets/api/send_chat_announcement.png "Node")
```cpp
Twitch->API->Chat->SendChatAnnouncement(
    const FString& Message,
    const FString& Color,
    const TFunction<void()>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter | Type        | Example Value                                  |
| --------- | ----------- | ---------------------------------------------- |
| Message   | FString     | "An important notice from TwitchIO!"           |
| Color     | FString     | "primary", "blue", "green", "orange", "purple" |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#send-chat-announcement)**  
None

### Send Shoutout
**Additional Scopes Required:** Shoutouts  
*Sends a shoutout for the specified channel ID.*

![Node](./assets/api/send_shoutout.png "Node")
```cpp
Twitch->API->Chat->SendShoutout(
    const FString& RecipientID,
    const TFunction<void()>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter     | Type        | Example Value  |
| ------------- | ----------- | -------------- |
| RecipientID   | FString     | "12345678"     |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#send-a-shoutout)**  
None

## Raids

### Start Raid
**Additional Scopes Required:** Raids  
*Start a raid to the specified channel ID.*

![Node](./assets/api/start_raid.png "Node")
```cpp
Twitch->API->Raids->StartRaid(
    const FString& RecipientID,
    const TFunction<void(const FStartRaidResult& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter     | Type        | Example Value  |
| ------------- | ----------- | -------------- |
| RecipientID   | FString     | "12345678"     |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#start-a-raid)**  
| Argument      | Type     |
| ------------- | -------- |
| created_at    | FString  |
| is_mature     | bool     |

## Users

### Get Users
**Additional Scopes Required:** None  
*Get additional user data for the specified channel IDs and/or names.*

![Node](./assets/api/get_users.png "Node")
```cpp
Twitch->API->Users->GetUsers(
    const TArray<FString>& ChannelIDs,
    const TArray<FString>& ChannelNames,
    const TFunction<void(const FUsersData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**
| Parameter    | Type        | Example Value   |
| ------------ | ----------- | --------------- |
| ChannelIDs   | FString[]   | ["12345678"]    |
| ChannelNames | FString[]   | ["TTimeGaming_"] |

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**  
| Argument                | Type        |
| ----------------------- | ----------- |
| data                    | *object[]*  |
| &emsp;id                | FString     |
| &emsp;display_name      | FString     |
| &emsp;login             | FString     |
| &emsp;type              | FString     |
| &emsp;broadcaster_type  | FString     |
| &emsp;description       | FString     |
| &emsp;profile_image_url | FString     |
| &emsp;offline_image_url | FString     |
| &emsp;created_at        | FString     |

### Get Broadcaster
**Additional Scopes Required:** None  
*Get user data based on the stored broadcaster token.*

![Node](./assets/api/get_broadcaster.png "Node")
```cpp
Twitch->API->Users->GetBroadcaster(
    const TFunction<void(const FBroadcasterData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**  
| Argument          | Type    |
| ----------------- | ------- |
| id                | FString |
| display_name      | FString |
| login             | FString |
| type              | FString |
| broadcaster_type  | FString |
| description       | FString |
| profile_image_url | FString |
| offline_image_url | FString |
| created_at        | FString |

### Get Chatter
**Additional Scopes Required:** None  
*Get user data based on the stored chatter token.*

![Node](./assets/api/get_chatter.png "Node")
```cpp
Twitch->API->Users->GetChatter(
    const TFunction<void(const FChatterData& Notification)>& OnSuccess,
    const TFunction<void(const FString& Error)>& OnFailed
);
```

**Input Parameters**  
None

**[Notification Data](https://dev.twitch.tv/docs/api/reference/#get-users)**  
| Argument          | Type    |
| ----------------- | ------- |
| id                | FString |
| display_name      | FString |
| login             | FString |
| type              | FString |
| broadcaster_type  | FString |
| description       | FString |
| profile_image_url | FString |
| offline_image_url | FString |
| created_at        | FString |
