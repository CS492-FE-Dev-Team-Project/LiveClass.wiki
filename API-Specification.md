# HTTP


# Websocket

### Event specifications
1. JoinLecture

    ##### Description       
    Given `lectureId`, join Socket room `Lecture_${lectureId}`

    ##### Request type
    ```JS
    {
        lectureId: number
        textMessage: string
    }
    ```

    ##### Return type  
    emit 'JoinLecture' - back to sender
    ```JS
    {
        lectureId: number
        status: number
    }
    ```


---

| Event name                    | Request type                 | Return type            | description       |
| ----------------------- | -------------------- | ------------------- | ----------------- |
| JoinLecture| {number} lectureId | - | Given `lectureId`, join Socket room `Lecture_${lectureId}` |
| ChatTextMessage | {number} lectureId <br /> {string} textMessage | - | send local chat to other clients in the same room | 
| InstructorTimeChange| {number} lectureId <br /> {number} newtime | - | send changed time to other clients in the same room | 
| InstructorPlay| {number} lectureId | - | send play event to other clients in the same room | 
| InstructorPause| {number} lectureId | - | send pause event to other clients in the same room | 
| TimeMarkerClicked| {number} lectureId <br /> {number} markerId <br /> {MarkerType} markerType | - | send TimeMarkerClicked event back to the sender's chat component  | 