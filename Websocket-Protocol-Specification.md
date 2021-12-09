LiveClass는 실시간 통신을 위해 대부분의 IO를 Websocket을 이용해서 처리합니다.

웹소켓 프로토콜을 위해서 room 기능과 broadcasting 기능을 제공하는 socket.io 라이브러리를 사용하였습니다.

이 문서는 다음과 같이 구성되어 있습니다.
- 이벤트 이름
- 이벤트가 Client -> Server로 emit될 때 필요한 data type
- 서버 상태 변화
- 이벤트가 Server -> Client로 emit될 때 지니는 data type

# Class Protocol Events

Class에 접속할 때와, 접속한 이후로 사용되는 이벤트들입니다.

## JoinClass

Classroom에 입장하는 프로토콜입니다.

- Client -> Server

  - Data
  ```js
  {
    classUuid: string
  }
  ```
  - Server State Change

  classUuid에 해당하는 Class 소켓 룸으로 입장합니다.

- Server -> Client
  - Data
  ```js
  {
    classUuid: string;
    instructor: // instructor information

  }
  ```

-**Return type**  
emit 'JoinClass' - back to sender
```js
{
  classUuid: string,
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
  classUuid: string,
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
  classUuid: string,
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
  classUuid: string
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
  classUuid: string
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
  classUuid: string,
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