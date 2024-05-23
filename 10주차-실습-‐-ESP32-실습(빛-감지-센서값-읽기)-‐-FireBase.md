* 목차
  * Firebase
  * Serial Plotter 
  * ESP32실습
     * Firebase 프로젝트 만들기
     * 빛 감지 센서값 읽기
     * 빛 센서값 데이터 로깅
     * Firebase의 데이터 활용  
     * Firebase 웹 앱 호스팅

# Firebase에 대하여

![image](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/586b77a7-770c-439e-9a7f-38b824c6c022)


Firebase는 Google이 제공하는 애플리케이션 개발 플랫폼으로, 실시간 데이터베이스, 인증, 호스팅, 푸시 알림 등 다양한 클라우드 서비스를 통합적으로 제공합니다.   
 이를 통해 개발자는 서버 관리 없이도 빠르고 효율적으로 애플리케이션을 개발하고 배포할 수 있습니다.

# Serial Plotter 

"Serial Plotter"는 일반적으로 Arduino IDE(Integrated Development Environment)에서 제공하는 도구로,    
시리얼 데이터를 그래픽으로 실시간 시각화할 수 있게 해줍니다.   
이 도구를 사용하면 센서 값이나 기타 데이터를 그래프로 쉽게 확인할 수 있습니다.    
다음은 Serial Plotter에 대한 설명입니다:

# ESP32실습
## Firebase 프로젝트 만들기

먼저 Firebase 사이트에 들어가 로그인을 해줍니다. 
  
<img width="1624" alt="스크린샷 2024-05-22 오전 1 37 42" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7c4d04bf-93fa-46d0-b438-c0a48a208ff4">

로그인 후 첫 화면에서 프로젝트 만들기를 선택합니다.

![스크린샷 2024-05-22 오전 1 37 51](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/041e563f-5a94-4fd0-a42a-43e757de7acf)

프로젝트 이름은 ESP32-LED로 지정해 주었습니다.

<img width="1624" alt="3" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/54705579-6af7-4954-af0b-e8c4fb12c85b">

이 프로젝트에서 Google 에널리틱스 사용 설정을 해제해줍니다.

<img width="812" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4c306d36-90a3-407f-a12b-ec224881ad6a">

생성된 화면입니다.

<img width="1624" alt="5" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/d38736ee-fba2-41e5-b665-5c2b97d2e2ec">

왼쪽 빌드에 들어간 뒤 RealTime Database를 클릭하여 줍니다.

<img width="248" alt="6" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ad5e4dba-60cc-4164-8dff-a2abad8a5027">

다음으로 데이터베이스 만들기를 클릭하여 줍니다.

<img width="1624" alt="7" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/40d6d6c6-67e0-4bef-a98f-13da74acab2e">

데이터베이스 설정에서 데이터베이스 위치는 미국으로 설정해줍니다.

<img width="1624" alt="8" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/660ec66d-50f7-49dc-a1cc-09a97efa228d">

다음으로는 꼭 테스트 모드에서 시작을 클릭하여 줍니다.

<img width="1624" alt="9" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/532e07a7-4103-4621-9b1f-285f6e933720">

데이터베이스의 URL을 확인 및 복사해 둡니다. 

<img width="1624" alt="10" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6f39c0e2-20b3-4bf5-bea3-08774b7d06f2">

Database의 읽기, 쓰기 규칙을 설정해 줍니다.

<img width="868" alt="스크린샷 2024-05-22 오전 1 57 36" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/5eb7f0f0-961f-4e73-b5b9-63c96ef2ca29">

왼쪽 아래에 있는 >    
아이콘을 클릭하여 사이드 바를 나타나게 한 뒤 Authentication 섹션으로 이동하여 준 후 시작하기를 눌러줍니다.

<img width="1624" alt="12" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/49e205c3-30c6-4bc2-8d5e-aee2084b8686">

다음으로 익명(Anonymous)방식을 선택하여 줍니다.

<img width="975" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f9aa2344-6a69-4db5-912c-7e76807ab82d">

사용 설정을 on하여 줍니다.

<img width="1624" alt="스크린샷 2024-05-22 오전 2 02 04" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/db0ce83d-e52a-4ea0-8048-ee543cb5e739">

프로젝트 설정으로 이동 하여줍니다.

<img width="1059" alt="스크린샷 2024-05-22 오전 2 03 04" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4d7c8760-9625-4a5d-abce-aa32aeb7fd7c">

웹API키를 확인하고 복사해 둡니다.

<img width="709" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/465e7671-91fa-4314-afa1-937ad939eff1">

> 라이브러리 설치

Firebase ESP32 Client by Mobizt를 검색하고 설치하여 줍니다.   
(저는 에러가 발생하여 최신버진이 아닌 4.3.10 버전으로 다운로드 해주었습니다.)
<img width="1079" alt="스크린샷 2024-05-22 오전 2 08 44" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b17a2e1d-5570-4948-b4b8-cba04289df3d">

실습 코드 1입니다.

<img width="450" alt="1" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/882f4660-5f25-4cad-be8c-1972272cd36e">

<img width="450" alt="2" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/560755d2-958b-4bbe-a03a-5a76de8a696e">

<img width="550" alt="3" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4bce6844-7276-4b08-bf65-e828ce585c4f">

<img width="470" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f2e52089-091f-45ff-9869-a1df4239b43b">

결과 값입니다.   
Firebase의 ledState값에 따라 ESP32의 내장 LED가 켜지거나 꺼짐을 확인할 수 있습니다.

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/1e3d96b9-6552-4af3-aea4-0674991d193b

## 빛 감지 센서값 읽기

코드입니다.

<img width="473" alt="실습2-코드" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/450032e1-f32d-4449-895f-9f436e216c2d">

결과 값입니다.   
시리얼 모니터를 열고 값을 확인해 보면, 빛 감지 센서를 가렸을 때 값이 변경되는 것을 확인할 수 있습니다.

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/64b89467-87e8-4254-b884-9423bb2b5cf2

## 빛 센서값 데이터 로깅
코드는 실습1과 동일합니다.

결과 값입니다.

<img width="1023" alt="스크린샷 2024-05-22 오전 4 04 26" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/e3f3b4e1-398f-4dda-abfe-c8078f131a06">

## Firebase의 데이터 활용

새 프로젝트를 생성 해줍니다.

<img width="721" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/717d4c4d-0ff1-4c24-9ba4-e335ed6cbab7">

웹 앱 아이콘을 선택하여 앱 설정으로 진입합니다.

<img width="726" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/26277aa6-7d3d-4c27-a39f-512014c81141">

앱 이름을 정해 주고 “앱 등록” 버튼을 클릭해 줍니다.

<img width="491" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/8f932779-6982-47c5-a5ba-d6b668ef5f27">

다음으로 <script> 태그 사용을 클릭해 줍니다. 아래에 나타나는 script는 copy한 뒤 나중에 html 파일 작성시 사용합니다.

<img width="868" alt="스크린샷 2024-05-22 오전 4 06 26" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/1ccc63eb-4b83-458f-a0f8-622e4d5e919b">

실습 코드입니다. 
> 방금 copy 했던 script와 조합하여 수정하여줍니다.

<img width="740" alt="스크린샷 2024-05-22 오후 10 12 26" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/33bf6cf1-2ae9-4210-9e44-ce666101d9cb">
<img width="648" alt="스크린샷 2024-05-22 오후 10 12 41" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6a2825b5-a82c-4858-a5ff-14e6955775d4">
<img width="623" alt="스크린샷 2024-05-22 오후 10 12 51" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aa78a765-126d-440c-a20c-9d6d67c8c097">

실행 결과 입니다.
> ESP32에 보내서 Firebase에 저장되는 데이터들이 실시간으로 그래프 그려지는 것을 확인할 수 있습니다.
<img width="1624" alt="스크린샷 2024-05-22 오전 4 44 08" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/99cd5b3a-8705-43a6-94f6-fb5dbc1cc3ab">

## Firebase 웹 앱 호스팅

 1. firebase ClI설치하기

![KakaoTalk_Photo_2024-05-24-01-29-42 012](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ebf3b603-bdc0-4f24-b590-223013d3826c)

2. firebase-tools-instant-wine.exe를 실행 해 줍니다.

<img width="400" alt="2" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/c8a71169-edca-4385-b04f-9d2dc166962a">

3. firebase 로그인 메세지가 발생하고 인터넷 브라우저 창이 열리며 로그인 실행할 수 있게 됩니다.   
로그인이 완료되면, Firebase 프롬프트를 사용할 수 있게 된다.

<img width="734" alt="3" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/335e12da-4dc1-4b55-9a98-77e441081bc8">

4. 실행 파일을 프로젝트 폴더로 복사하여 실행하거나    
아래 명령어를 실행하여 Working Directory를 설정합니다.

① cd: 현재 폴더 확인하거나 지정한 폴더로 이동

② d: d:\ 드라이브로 이동

③ mkdir project: 현재 폴더에 project폴더 만들기

④ cd project: project폴더로 이동

⑤ cd: 현재 폴더 확인 “d:\project”

<img width="734" alt="4" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ce348247-f668-4684-8918-5f48baa2445a">

5. firebase projects:list 명령어를 사용하여 Firebase 프로젝트 리스트를 확인합니다.

<img width="734" alt="KakaoTalk_Photo_2024-05-24-01-29-41 002" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/87022457-97e1-416b-8bb2-c121edb1a367">

6. firbase init  명령어를 실행하여 프로젝트 및 hosting 설정을 진행합니다.

<img width="734" alt="KakaoTalk_Photo_2024-05-24-01-29-41 004" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a4d63742-b69a-4619-9c95-410a0ad636a7">

7. firebase 프로젝트 초기화.  
 ① “Use an existing project”를 선택합니다.   
 ②  화살표 키로 “ESP32-LIGHT-SENSOR”를 선택 후 엔터를 칩니다.   
 ③  호스팅 설정은 기본값을 사용할 예정이므로 다음 질문에 모두 엔터를 쳐 종료합니다.   
What do you want to use as your public directory? (public) <엔터>.  
Configure as a single-page app (rewrite all urls to /index.html)? (y/N) <엔터>.  
Set up automatic builds and deploys with GitHub? (y/N) <엔터>

<img width="734" alt="KakaoTalk_Photo_2024-05-24-01-29-42 007" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/d05d95eb-c970-4453-86b6-a22faf919e53">

8. 챕터 7.4.2.에서 작성한 index.html을 d:\project\public 폴더로 복사합니다.  

<img width="610" alt="KakaoTalk_Photo_2024-05-24-01-29-42 006" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/dd208ceb-73cc-490c-a21a-8b7f2b983039">   

9. Firebase deploy 명령어를 사용하여 웹 앱 호스팅을 시작합니다.   

<img width="734" alt="KakaoTalk_Photo_2024-05-24-01-29-42 008" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a4685431-a4c0-4b7e-9105-ec1c625f6f4c">

10. CLI화면에 표시된 Hosting URL을 브라우저에 입력해 주면 세계 어디서나 ESP32에서 보내는 빛 센서 값
을 모니터링할 수 있습니다.

<img width="1280" alt="KakaoTalk_Photo_2024-05-24-01-29-42 011" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/1cc7bca6-0112-4dea-9ae0-0309d6d8a4d6">
