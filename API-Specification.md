# HTTP

## Lobby API (Lobby Page에서 사용될 API들)
#### Create Class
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

#### Join Class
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

#### Get Class List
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


## In Class API (Class Page에서 사용될 API)

#### Get Lecture List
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

#### Create Lecture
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

#### Join Lecture (Get lecture info)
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

#### Get Student List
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

#### Get Chatting
Classmate과의 채팅 가져오는 API (❓ 1:1 채팅?)


## In Lecture (
#### Send Audiomessage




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