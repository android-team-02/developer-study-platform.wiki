> Android 13(API level 33) 이상부터는 런타임 알림 권한이 필요하다.

### 1. 런타임 알림 권한 요청
#### 1. 스터디 만들기 화면
![스터디 만들기 화면](https://github.com/android-team-02/developer-study-platform/assets/58517873/f08a8ff9-1dee-474b-bc9c-03d074c73b7d)
#### 2. 스터디 참여하기 다이얼로그
![스터디 참여하기 다이얼로그](https://github.com/android-team-02/developer-study-platform/assets/58517873/3c96debc-d56f-4455-914d-b26891072b2a)
#### 3. 알림 권한이 필요한 이유를 설명하는 다이얼로그
![알림 권한이 필요한 이유를 설명하는 다이얼로그](https://github.com/android-team-02/developer-study-platform/assets/58517873/315079c5-aad6-49db-8321-dc10d3cd4ec0)

***

### 2. 채팅방 별로 알림 설정
#### 1. 알림 off -> on
![알림 off -> on](https://github.com/android-team-02/developer-study-platform/assets/58517873/d093a26d-4464-44a7-bd45-ea62a66480d8)
#### 2. 알림 on -> off
![알림 on -> off](https://github.com/android-team-02/developer-study-platform/assets/58517873/c4aca89f-7bda-4daa-a802-310789ac1ecc)

***

### 3. 메시지 전송 시 백그라운드 알림
- 알림 전송된 uid와 현재 파이어베이스 uid를 비교하여, 메시지 전송자가 자기 자신이 아닐 때만 백그라운드 알림 표시
- 알림 클릭 시 해당 채팅방으로 이동