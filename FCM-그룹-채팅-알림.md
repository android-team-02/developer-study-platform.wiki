> Android 13(API level 33) 이상부터는 런타임 알림 권한이 필요하다.

### 1. 런타임 알림 권한 요청
#### 1. 스터디 만들기 화면
![스터디 만들기 화면](https://github.com/android-team-02/developer-study-platform/assets/58517873/673336fd-d625-43c7-9f6c-12b88cd2871e)
#### 2. 스터디 참여하기 다이얼로그
![스터디 참여하기 다이얼로그](https://github.com/android-team-02/developer-study-platform/assets/58517873/338d8235-6742-4b18-84ac-b6b7f7669627)
#### 3. 알림 권한이 필요한 이유를 설명하는 다이얼로그
![알림 권한이 필요한 이유를 설명하는 다이얼로그](https://github.com/android-team-02/developer-study-platform/assets/58517873/1934b5e9-95fe-4b10-9188-8e05dd194fa1)

***

### 2. 채팅방 별로 알림 설정
#### 1. 알림 off -> on
![알림 off -> on](https://github.com/android-team-02/developer-study-platform/assets/58517873/21570ad8-8bc3-4696-bd52-3c562628582c)
#### 2. 알림 on -> off
![알림 on -> off](https://github.com/android-team-02/developer-study-platform/assets/58517873/631b1579-a051-4aa3-84aa-a635a01a31d9)

***

### 3. 메시지 전송 시 백그라운드 알림
- 알림 전송된 uid와 현재 파이어베이스 uid를 비교하여, 메시지 전송자가 자기 자신이 아닐 때만 백그라운드 알림 표시
- 알림 클릭 시 해당 채팅방으로 이동