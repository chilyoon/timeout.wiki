# 1. 디스코드 비속어 필터링 타임아웃 봇
디스코드내에 채팅창에서 비속어를 사용하게 된다면 봇이 비속어를 탐지하여 비속어를 사용한 유저에게 타임아웃을 적용하는 기능이다.
## 1.1 타임아웃의 기능
서버에 있는 관리자가 유저에게 타임아웃을 적용하게 된다면 다음과 같은 상태가 적용된다.
```
1. 채팅창에 채팅을 치거나 채팅에 반응할 수 없음
2. 음성 채널에 접속 불가
3. 기존에 음성 채널에 참가 중이었다면 자동으로 연결 해제
```
* 서버에 있는 유저를 우클릭하면 타임아웃을 할 수 있는 버튼이 있다.

![timeout](https://github.com/chilyoon/timeout/blob/main/image/discord%20timeout.png)
* 타임아웃 시간 설정 화면

![duration](https://github.com/chilyoon/timeout/blob/main/image/timeout%20duration.png)
* 타임아웃이 적용된 화면

![status1](https://github.com/chilyoon/timeout/blob/main/image/timeout%20status1.PNG)
![status2](https://github.com/chilyoon/timeout/blob/main/image/timeout%20status2.PNG)

# 2. 프로그램 실행 방법
## 2.1 디스코드 봇 생성 방법
* [링크](https://discord.com/developers/applications)로 접속하여 New Application 버튼을 누른 뒤 원하는 이름을 설정하면 된다.
* New Application을 생성 완료 했다면 SETTINGS에 Bot으로 들어가서 Add Bot을 눌러 봇을 생성한다.
## 2.2 token 생성 파일
* Bot에 있는 TOKEN 번호를 생성하여 Copy 버튼을 눌러 복사 후 token.txt 파일을 생성하고 붙여넣으면 된다.

![token](https://github.com/chilyoon/timeout/blob/main/image/discord%20token.PNG)
## 2.3 실행하기
* 2.1과 2.2 모두 생성 완료 후 [timeout.py](https://github.com/chilyoon/timeout/blob/main/timeout.py)를 실행하면 된다.

# 3. 추가 설정 기능
## 3.1 타임아웃 시간 변경 방법
추후 추가 예정
## 3.2 비속어 리스트 추가/제거 방법 설명
추후 추가 예정

# 4. 프로그램 실행 화면
추후 추가 예정

# 5. 주의할 점
```
1. 디스코드 서버 관리자는 비속어 필터링이 되어도 타임아웃이 적용되지 않는다.
2. token.txt 파일이 없으면 실행이 안되니 반드시 생성해야 한다.
3. token 번호로 실행하는 거기 때문에 token 번호는 절대 외부에 노출되면 안 된다.
```

# 6. 사용 소스
 * [timeout](https://github.com/Junyoung-Shin-22/timeout)
 * [KoreanBadwordDetection](https://github.com/Seol7523/KoreanBadwordDetection)

# 7. 라이센스
추후 추가 예정