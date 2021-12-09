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
    {
      userId: number;
      userName: string;
      memberType: MemberType.INSTRUCTOR;
    },
    status: number
  }
  ```

