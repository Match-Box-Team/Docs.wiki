### 채널

| 공개채널                                              | 채널 조회       | GET        | /channels                                    |   | {     |
|---------------------------------------------------|-------------|------------|----------------------------------------------|---|-------|
|     "channel": [                                  |
|         {                                         |
|             "name": "#_announcement",             |
|             "is_public": "true"                   |
|         },                                        |
|        {                                          |
|             "name": "@_staratr비밀방",               |
|              "is_public": "false"                 |
|         }                                         |
|     ]                                             |
| }                                                 |             |            |
| 공개채널                                              | 채널 만들기      | POST       | /channels                                    | { |
|     "channel": {                                  |
|         "name": "string",                         |
|         "password": "number",                     |
|         "is_public": "boolean",                   |
|     }                                             |
| }                                                 |             |            |                                              |
| 내가 속한 채널 페이지                                      | 내가 속한 채널 조회 | GET        | /channels/my                                 |   | {     |
|     "channel": [                                  |
|     {                                             |
|             "channel_id": "string",               |
|              "name": "string",                    |
|              "is_public": "boolean",              |
|              "is_DM": "boolean",                  |
|              “count”: “number”                    |
|              "user": [                            |
|                  {                                |
|                     "nickname": "string",         |
|                     "image": "string",            |
|                  },                               |
|                 {                                 |
|                     "nickname": "string",         |
|                     "image": "string",            |
|                 } ,                               |
|               ],                                  |
|              "chat": {                            |
|                   "computed_chat_count": "number" |
|                   “time”: “number”                |
|              }                                    |
|          },                                       |
|         ]                                         |
| }                                                 |
|                                                   |
|                                                   |
|                                                   |
|                                                   |             |            |
| 채팅방 페이지                                           | 채팅방 입장      | POST       | /channels/:channel_id/join                   |   |       |   |   |
| 채팅방 페이지                                           | 채팅 로그 가져오기  | GET,Socket | /channels/:channel_id                        |   | {     |
|     "channel_id": "ididid",                       |
|     "channel_name": "mychatroom",                 |
|     "chat": [                                     |
|         {                                         |
|                  "user": {                        |
|                   "user_id": "idid",              |
|                   "nickname": "abc",              |
|                   "image": "imageurl",            |
|                   “userChannel” : {               |
|                       “is_admin”: “bool”,         |
|                       “is_mute”: “bool”           |
|                   }                               |
|              },                                   |
|             "chat_id": "3947",                    |
|             "message": "contents of message",     |
|             "timestamp": "2023-04-07 17:34",      |
|         },                                        |
|         {                                         |
|                  "user": {                        |
|                   "user_id": "idid",              |
|                   "nickname": "abc",              |
|                   "image": "imageurl",            |
|                   “userChannel” : {               |
|                       “is_admin”: “bool”,         |
|                       “is_mute”: “bool”           |
|                   }                               |
|              },                                   |
|             "chat_id": "3948",                    |
|             "message": "contents of message2",    |
|             "timestamp": "2023-04-07 17:36",      |
|         },                                        |
|     ]                                             |
| }                                                 |             |            |
| 채팅방 페이지                                           | 친구 초대       | Socket     | /channels/:channel_id/invite                 | { |
|     "user_id": "UUID",                            |
| }                                                 |             |            |                                              |
| 채팅방 페이지                                           | 친구 조회 결과    | GET        | /channels/:channel_id/invite                 |   | {     |
|         “user_id”: “string”                       |
|         “nickname”: “string”,                     |
|         “image”: “string”,                        |
|         “UserChannel”: {                          |
|             “isOnChannel”: “bool”                 |
|         }                                         |
| }                                                 |             |            |
| 채팅방 페이지                                           | 채팅방 설정      | PATCH      | /channels/:channel_id                        | { |
|     “password”: “1111”                            |
| }                                                 |             |            |                                              |
| 채팅방 페이지                                           | 채팅 작성       | POST       | /channels/:channel_id                        | { |
|     “message”: “first chat”,                      |
|     “time”: “timestamp”,                          |
| }                                                 |             |            |                                              |
| 채팅방 페이지                                           | 친구 목록       | GET        | /channels/:channel_id/friends                |   | {     |
|     userChannel: [                                |
|         {                                         |
|             “user”: {                             |
|                   “image”: “string”,              |
|                   “nickname”: “string”            |
|                   “friend”: {                     |
|                         “friend_id”: “string”     |
|                    }                              |
|               }                                   |
|           “is_admin”: “bool”                      |
|          }                                        |
|     ],                                            |
| }                                                 |             |            |
| 채팅방 페이지                                           | 친구 추가       | POST       | friends api - 친구 추가 재활용                      |   |       |   |   |
| 채팅방 페이지                                           | 음소거         | PATCH      | /channels/:channel_id/member/:user_id/mute   |   |       |   |   |
| 채팅방 페이지                                           | 음소거 해제      | PATCH      | /channels/:channel_id/member/:user_id/unmute |   |       |   |   |
| 채팅방 페이지                                           | 관리자 설정      | PATCH      | /channels/:channel_id/member/:user_id/admin  |   |       |   |   |
| 채팅방 페이지                                           | 나가기         | DELETE     | /channels/:channel_id                        |   |       |   |   |
| 채팅방 페이지                                           | 킥           | DELETE     | /channels/:channel_id/member/:user_id        |


### 게임

[[게임 API](https://www.notion.so/3077e23b15194182ac283a13124a6673)](https://www.notion.so/3077e23b15194182ac283a13124a6673)

### 어카운트/프렌드

[[account API](https://www.notion.so/e72153d50bdc4c3298fc7ca79c4ae82e)](https://www.notion.so/e72153d50bdc4c3298fc7ca79c4ae82e)

[[friends API](https://www.notion.so/3a4af2796a9943d398149e65f3acbc13)](https://www.notion.so/3a4af2796a9943d398149e65f3acbc13)