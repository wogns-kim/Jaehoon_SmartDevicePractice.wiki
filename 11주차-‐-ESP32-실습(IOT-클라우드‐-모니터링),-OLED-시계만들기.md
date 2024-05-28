* 목차
  * Firebase vs AWS
  * NTP (Network TimeProtocol) 서버
  * ESP32실습
     * Firebase를 이용한 데이터 저장 및 활용
     * OLED 디스플레이 문자 출력
     * NTP 서버로 시간 정보 얻기

* ESP32실습
## Firebase를 이용한 데이터 저장 및 활용

[https://cloud.arduino.cc/](https://cloud.arduino.cc/)에 login 한 후에 오른쪽 상단의 메뉴를 통해 Cloud 사이트로 이동하여 줍니다.
<img width="700" alt="아두이노과제1" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/1a011f28-c9a4-4321-a299-25b00d3425c7">

Thing tab 에서 "CREATE THING" 버튼을 클릭합니다.

<img width="1281" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/9fda4083-fcb5-445f-9c47-beb77caaed03">

프로젝트의 이름을 입력합니다. 그리고 “ADD VARIABLE” 버튼을 클릭합니다. (저는 start로 지어줬습니다.)

<img width="1297" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f9208949-8146-448b-b2fc-3c64ac5eaabd">

LED 상태를 제어하기 위한 led_state 변수 추가합니다.

<img width="832" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ab227070-f10f-4bf6-9b36-d6f1041f66a7">

온습도 센서를 모니터링하기 위한 temperature변수 추가합니다.

<img width="636" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/52e30b76-ac0e-4145-8223-1019d01bca1e">

“Associated Device” 섹션에서 “Select Device” 버튼을 클릭합니다.

<img width="923" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7dd9da35-3ec2-429c-8564-35ef11d08b51">

“SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭합니다.

<img width="646" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/98578018-bb28-4805-a2e3-f0afd6de122e">

<img width="601" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/5de09206-e8eb-40d2-9cc4-11d166055783">

ESP32를 선택하고 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택합니다.
Device의 이름을 정하고 다음으로 진행합니다.

<img width="804" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/19d6642d-d6bb-4cc9-89cf-8146759b69ef">

<img width="644" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a01af4ba-a1d0-4068-a4d7-f1c940ee9dd1">

“Device ID”와 “Security Key”를 받게 됩니다. “Security Key”는 이 화면에서만 조회할 수 있으므로 꼭 메모해 두도록 합시다!

<img width="605" alt="스크린샷 2024-05-28 오후 8 27 35" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/eea9f883-8471-4e13-ba61-b72c58817a17">

Network” 섹션에서 “Configure”버튼을 클릭합니다.   
(다음화면에서 ->네트워크 이름, 네트워크 암호 및 “Security Key”를 입력한 뒤 완료 되면 저장하여 줍니다.)

<img width="876" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/5720965b-f1af-4cc8-a13a-4b5e73782890">

“Sketch” 탭에서는 자동으로 생성된 스케치 파일을 볼 수 있습니다

<img width="1426" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7b372e91-f797-4c78-9c3b-4b126b54caf8">

다음으로는 loop() 함수에 아래 코드를 작성하여 줍니다.   

<img width="608" alt="스크린샷 2024-05-28 오후 8 44 18" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/338a6fcd-8f70-430f-a513-fe1a84c99944">

USB 포트를 통해 스케치를 업로드하려면 Create Agent가 필요합니다.
스케치 탭에 진입했을 때 아래 메시지 창이 뜬다면 Create Agent가 설치되어 있지 않은 것입니다.]
“Learn More”를 누르면 download 링크를 확인할 수 있습니다

<img width="1103" alt="스크린샷 2024-05-28 오후 8 46 41" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aa0d6747-14e0-43f4-9c6b-cfb657a44a89">

Learn More 를 클릭시 나오는 화면 입니다.   

(Arduino Create agent installation page 클릭하여 다운로드 해줍니다.)
<img width="896" alt="스크린샷 2024-05-28 오후 10 41 50" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/9c259110-b318-4b97-b9fc-ab83d378e680">

Arduino Cloud 홈페이지에서 Dashboard 메뉴를 클릭하여 대시보드에 엑세스할 수 있습니다.

<img width="1010" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/dd03db3a-1dfa-44be-814c-9f089cf73f4e">

switch 위젯을 선택 한 뒤 Link Variable 버튼을 클릭해 줍니다.    
Esp32와 변수(led_state)를 선택하여 위젯에 연결해 줍니다.

<img width="976" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/e7ced3db-0b8e-4acc-9d92-0e6efcfbe2cb">

<img width="1345" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/42f66406-580c-4a6c-b54d-bfeca8e0c77d">

temperature를 모니터링할 Chart 위젯을 추가하여 줍니다.

<img width="804" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/834158bf-581e-4689-a70d-75ffe44051ae">

스위치를 작동하여 불빛을 키고 끄는 모습을 확인하실수 있습니다.

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/5429c0b3-86d1-47ad-8d7b-a997ca6ad013

##  NTP 서버로 시간 정보 얻기

Adafruit_SSD1306 라이브러리와.  
Adafruit_GFX 라이브러리 두 가지 라이브러리를 설치하여 줍니다.

<img width="360" alt="스크린샷 2024-05-28 오전 3 01 07" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7c33f653-b046-4457-9229-cb4f81fa17ce">

OLED 디스플레이를 위한 코드 입니다.
<img width="574" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/797ec340-b43e-42a8-a46b-e4275aff7172">

<img width="472" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/cb64e4d1-f61f-4435-8b84-079b11700b90">

실행 결과값 입니다.

![KakaoTalk_Photo_2024-05-28-23-02-49 001](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/12cc8d41-56e2-4198-8d64-da4b1876aa8f)


## NTP 서버로 시간 정보 얻기

코드입니다.

<img width="938" alt="스크린샷 2024-05-28 오후 11 07 14" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7aa0f79b-195b-4d05-9043-9f761e277dd3">

<img width="878" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/56f2bfd9-83bd-484c-91d2-53095c185a12">

<img width="903" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/82877b01-c170-4c5f-9313-7b8ab8d43df8">



실행 결과값 입니다.

![KakaoTalk_Photo_2024-05-28-23-02-49 003](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/929a67fc-b9ba-4acf-a4f9-2dc041d6c90f)


