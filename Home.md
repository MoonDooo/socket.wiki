# SoTalk 💬

### 네트워크 학기말 과제: TCP 통신, UDP통신등 Socket을 사용한 채팅기능 관련 서비스 만들기 :]

#### Duration: 2023.05.25 ~ 2023.06.12 ( 19 Days )

## 🎯 프로젝트 목표

- 회원가입, 로그인 기능
- 프로필 저장, 업데이트 기능
- 이미지 전송
- 그룹 검색 기능

## 👥 팀원 소개

|BE: 임경완|iOS: 양승현|
|:-:|:-:|
<img src="https://avatars.githubusercontent.com/u/47065431?v=4" width=150>|<img src="https://avatars.githubusercontent.com/u/96910404?s=400&u=9e3d914e4168c78643e358115a0294669793ca99&v=4" width=150>
[@MoonDooo](https://github.com/MoonDooo)|[@SHcommit](https://github.com/SHcommit)

## 구현
![image](https://github.com/MoonDooo/socket/assets/47065431/545d37ba-195b-4435-95e5-0510ee61f374)

### 이미지(파일) 전송
먼저 사용자가 이미지를 전송한다면 해당 사용자의 userId와 보내고자 하는 그룹의 id를 통해 관련 소켓을 찾습니다. 이때 group의 id는 서버 소켓을 user의 id는 클라이언트 소켓을 찾게 됩니다. 이미지는 FileStore를 통해 저장되며 파일명은 UUID로 저장합니다. 이 UUID를 group id에 해당하는 ServerSocket을 통해 클라이언트 소켓을 찾아 메세지를 보냅니다.

![image](https://github.com/MoonDooo/socket/assets/47065431/48a53a75-f1ae-4afb-a682-638e05232b52)
![image](https://github.com/MoonDooo/socket/assets/47065431/e2f13ccc-c86a-4b32-8b5c-f905a6c1e4a3)

*** 자세히 ***

## 체팅
![image](https://github.com/MoonDooo/socket/assets/47065431/16f6e6a1-6f61-4ac8-814d-0cd5d2ed39af)


### 실제 IOS와의 통신
<img src="https://github.com/SHcommit/SoTalk/assets/96910404/271a6fb5-766c-416a-bcec-a6f73a5d613a" width="900">|
|:-:|


### 이후 개선해야할 점

회원 가입과 로그인 기능에는 어떠한 보안 사항이 없다. 익명 서비스이긴 하지만 최소한의 보안 (가로채기, 위장 등)은 갖추어야 한다. 이에 Spring Security를 학습하고 이후 프로젝트에는 반드시 적용해볼 생각이다. 
아직 유지 보수성이 좋은 코드라고 생각되지 않는다. 소켓 세션 클래스는 리펙토링을 했음에도 아직 많은 책임을 가지고 있다. 또한 가독성이 한눈에 보기 어렵다. 코드마다 log를 찍으니 어떤 것이 핵심 코드인지 바로 눈에 들어오지 않는다. 해당 해결 방안을 앞으로도 탐색해보고자 한다.