# HTTP

## Lobby API (Lobby Page에서 사용될 API들)
#### Get Class List ✅
Lobby Page에서 보일 유저가 속한 Class 목록 가져오는 API

- Request

Nothing

- Return
Array of Below Data type.

|name | type | description|
|-- | -- | -- | 
|classCode | number | Class code|
|name | string | Name of the Joined Class|
|subtitle | string | Subtitle of Joined Class|
|memberType |  "Instructor" or "Student" | Member Type of the Class|

<br>

#### Create Class ✅
새 Class를 만들 때 사용하는 API
- Request

|name | type | required | description|
|-- | -- | -- | --|
|name | string | required | Name of the New Class|
|title | string | optional | Subtitle - Optional|

- Return

|name | type | description|
|-- | -- | -- | 
|classCode | number | Class code for Join|
|title | string | Name of the New Class|
|subtitle | string | Subtitle of new class|

<br>

#### Join Class ✅
기존의 Class에 Join할 때 사용하는 API

- Request

|name | type | required | description|
|-- | -- | -- | --|
|classCode | number | required | Class code|

- Return

|name | type | description|
|-- | -- | -- | 
|classCode | number | Class code|
|name | string | Name of the Joined Class|
|subtitle | string | Subtitle of Joined Class|

<br>

## In Class API (Class Page에서 사용될 API)

#### Get Lecture List ❌
Class에 등록된 lecture 리스트 가져올 때 사용하는 API
- Request

|name | type | required | description|
|-- | -- | -- | --|
|classCode | string | required | Name of the New Class|

- Return

|name | type | description|
|-- | -- | -- | 
|lectureId| number | Lecture Id for later use |
|lectureDate | string | Date of lecture |
|lectureName | string | Name of the lecture |
|playlist| string | Playlist set for the lecture |

<br>

#### Create Lecture ❌ 
새 Lecture을 만드는 API (Instructor만 가능)

- Request

|name | type | required | description|
|-- | -- | -- | --|
|classCode | string | required | Name of the New Class|
|lectureDate | string | Date of lecture |
|lectureName | string | Name of the lecture |
|playlist| string | Playlist set for the lecture |

- Return

|name | type | description|
|-- | -- | -- | 
|lectureId| number | Lecture Id for later use |

<br>

#### Join Lecture (Get lecture info) ❌ 
Class leftmenu의 lecture 클릭해서, 해당 Lecture에 들어가기

- Request

|name | type | required | description|
|-- | -- | -- | --|
|lectureId| number | Lecture Id for later use |

- Return

|name | type | description|
|-- | -- | -- | 
|lectureDate | string | Date of lecture |
|lectureName | string | Name of the lecture |
|playlist| string | Playlist set for the lecture |

<br>

#### Get Student List ❌ 
현재 class에 join한 member list 가져오기

- Request

|name | type | required | description|
|-- | -- | -- | --|
|classCode | string | required | Name of the New Class|

- Return
List of students

|name | type | description|
|-- | -- | -- | 
|userId| number| User Id for later use (1:1 chatting) |
|userName| string| Name to display |

<br>

#### Get Chatting ❌ 
Classmate과의 채팅 가져오는 API (❓ 1:1 채팅?)

<br>

## In Lecture (Marker, Audio-message, Chatting message 등)
#### Send Audiomessage

<br>

### Get Timeline markers ❌

개요
(`client/src/components/youtube.tsx` YouTube player component 내부에서) Timeline marker 정보를 DB에 요청해서 받아오기. 
받아온 정보 (아직 미정 - marker가 위치할 시간, 메시지 정보 등)를 바탕으로 player 위에 마커 생성

- Request data type
전체 마커 정보를 다 불러오거나, 특정 타입의 마커 정보만 불러오도록

| name                    | type                 | required            | description       |
| ----------------------- | -------------------- | ------------------- | ----------------- |
| lectureId | number | required |  lecture where markers are stored |
| markerType | MarkerType or -1 (all) | required | request markers with certain type or everything |

* MarkerType - #31 참고

- Return data type
Timeline marker의 핵심적인 정보 (추후 변경 가능)

| name                    | type                 | required            | description       |
| ----------------------- | -------------------- | ------------------- | ----------------- |
| time | number | required |  time (in seconds) when marker was set |
| markerType | MarkerType | required | type of the marker - for coloring | 

한 마커의 type은 위처럼 설정하고, API는 여러 마커들의 정보를 Array<Info> 형태처럼 반환

<br>

### Create Time Marker ❌

일단 원하는 시간대에 마커 만들고, 마커 클릭하면 slack thread 처럼 작동하도록

- Request data type

DB schema를 보니까, Marker가 ClassMember, Lecture랑 연결되어 있으므로 저 둘의 ID가 필요하다고 생각합니다.

| name       | type       | required | description                           |
| ---------- | ---------- | -------- | ------------------------------------- |
| lectureID       | number     | required | lecture where marker was set |
| time       | number     | required | time (in seconds) when marker was set |
| markerType | MarkerType | required | type of the marker - for coloring     |
| videoIndex | number | required | in which video among playlist the marker was set |

-  Return data type

| name     | type   | required | description                                                |
| -------- | ------ | -------- | ---------------------------------------------------------- |
| markerID | number | required | 생성된 마커의 id를 client 쪽에서 API 재호출 없이 알기 위해 |

<br>


### Get TimeMarker Discussion message ❌

마커 클릭하면, 관련된 메시지(채팅)이 떠야함 - slack thread 처럼 

- Request data type

| name     | type   | required | description                    |
| -------- | ------ | -------- | ------------------------------ |
| lectureId | number | required |  lecture where markers are stored |
| markerID | number | required | 해당 마커의 채팅 기록 가져오기 |



- Return data type

표시할 Message

| name     | type    | required | description                       |
| -------- | ------- | -------- | --------------------------------- |
| userId     | number | required | to decide 'isMy' later when messages are retrieved |
| userName | string  | required |                                   |
| date     | Date    | required | message creation date             |
| message  | string  | required |                                   |

🔥 isMy를 어떻게 판단할까? `client/src/data/chatMessages.ts`에 있는 더미데이터엔 있길래 일단 가져왔는데..
➡️ 각 사용자가 자신의 userID가 뭔지 알고 있게 하고, Message에 작성자 `userID` 정보를 저장해서 비교하는 방법?

<br>


###  Create TimeMarker Discussion message (🔥 아직 message entity 안 만듦) ❌

- Request data type

메시지가 생성돼서 보관될 마커ID + 메시지 정보들

| name     | type    | required | description                                   |
| -------- | ------- | -------- | --------------------------------------------- |
| markerID | number  | required | in which marker do you wish to store messages |
| userName | string  | required |                                               |
| isMy     | boolean | required | to distinguish if message is mine             |
| date     | Date    | required | message creation date                         |
| message  | string  | required |                                               |


- Return data type

None

<br>

---



# Websocket

### Event specifications
#### 1. JoinClass

-**Description**  
Given `classUuid`, join Socket room of given class

-**Request type**  
```js
{
  classUuid: number
}
```

-**Return type**  
emit 'JoinClass' - back to sender
```js
{
  classUuid: number,
  status: number
}
```

<br>

#### 2. ChatTextMessage 

-**Description**  
Send local chat to other clients in the same room

-**Request type**  
```js
{
  classUuid: number,
  currentUserName: string,
  textMessage: string
}
```

-**Return type**  
to(room).emit 'ChatTextMessage' - to every other clients in the same room
```js
{
  dateStr: string,
  textMessage: string,
  chatUserName: string,
  isMy: boolean
}
```

<br>

#### 3. InstructorTimeChange 

-**Description**  
Send changed time to other clients in the same room

-**Request type**  
```js
{
  classUuid: number,
  newtime: number
}
```

-**Return type**  
to(room).emit 'InstructorTimeChange' - to every other clients in the same room
```js
{
  newtime: number
}
```

<br>

#### 4. InstructorPlay 

-**Description**  
Send play event to other clients in the same room

-**Request type**  
```js
{
  classUuid: number
}
```

-**Return type**  
to(room).emit 'InstructorPlay' - to every other clients in the same room
```js
None
```

<br>

#### 5. InstructorPause 

-**Description**  
Send pause event to other clients in the same room

-**Request type**  
```js
{
  classUuid: number
}
```

-**Return type**  
to(room).emit 'InstructorPause' - to every other clients in the same room
```js
None
```

<br>

#### 6. TimeMarkerClicked 

-**Description**  
Send 'TimeMarkerClicked' event back to the sender's chat component  

-**Request type**  
```js
{
  classUuid: number,
  markerId: number,
  markerType: MarkerType
}
```

-**Return type**  
emit 'TimeMarkerClicked' - back to sender (chat component is listening)
```js
{
  markerId: number,
  markerType: MarkerType
}
```

<br>
<br>

정보 백업용 - 처음에 만들었던 테이블  
---

| Event name                    | Request type                 | Return type            | description       |
| ----------------------- | -------------------- | ------------------- | ----------------- |
| JoinLecture| {number} lectureId | - | Given `lectureId`, join Socket room `Lecture_${lectureId}` |
| ChatTextMessage | {number} lectureId <br /> {string} textMessage | - | send local chat to other clients in the same room | 
| InstructorTimeChange| {number} lectureId <br /> {number} newtime | - | send changed time to other clients in the same room | 
| InstructorPlay| {number} lectureId | - | send play event to other clients in the same room | 
| InstructorPause| {number} lectureId | - | send pause event to other clients in the same room | 
| TimeMarkerClicked| {number} lectureId <br /> {number} markerId <br /> {MarkerType} markerType | - | send TimeMarkerClicked event back to the sender's chat component  | 