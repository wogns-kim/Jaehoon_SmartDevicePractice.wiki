* 목차
  * Firebase vs AWS
  * NTP (Network TimeProtocol) 서버
  * ESP32실습
     * Firebase를 이용한 데이터 저장 및 활용
     * OLED 디스플레이 문자 출력
     * NTP 서버로 시간 정보 얻기
  * 결론 

# ⭐️Firebase vs AWS
### Firebase와 AWS 비교

Firebase와 AWS는 각각 다른 목적과 요구를 충족하는 클라우드 서비스 플랫폼입니다.

**서비스 범위:** Firebase는 모바일 및 웹 애플리케이션 개발에 초점을 맞추고 Realtime Database, Firestore, Authentication, Hosting, Cloud Functions, Analytics 등을 제공합니다. AWS는 컴퓨팅, 스토리지, 데이터베이스, 머신러닝, IoT, 보안 등 광범위한 클라우드 서비스를 제공하며 모든 유형의 애플리케이션을 지원합니다.

**사용 편의성:** Firebase는 쉬운 접근성과 간단한 통합을 제공하여 빠르게 시작할 수 있습니다. AWS는 강력하고 유연하지만 복잡하며 높은 학습 곡선을 가집니다.

**비용 구조:** Firebase는 많은 기능을 무료로 제공하지만 사용량 증가 시 비용이 증가합니다. AWS는 'Pay as you go' 방식으로 소규모부터 대규모 프로젝트까지 적합한 비용 구조를 제공합니다.

**통합 및 확장성:** Firebase는 모바일 및 웹 애플리케이션에 최적화되어 있고 Google 서비스와의 통합이 용이합니다. AWS는 광범위한 API와 도구를 제공하며 글로벌 확장성을 지원합니다.

**개발자 지원:** Firebase는 구글의 지원과 풍부한 문서, 자습서를 제공하며, 빠르게 성장하는 개발자 커뮤니티가 있습니다. AWS는 광범위한 문서와 강력한 기술 지원을 제공하며, 대규모 글로벌 커뮤니티와 다양한 행사, 컨퍼런스를 개최합니다.

**시장 적합성:** Firebase는 소규모 프로젝트, 스타트업, 개인 개발자에게 적합하며, 신속한 프로토타입 제작과 테스트에 유리합니다. AWS는 대기업, 중대형 프로젝트, 복잡한 아키텍처에 적합하며, 글로벌 확장성과 데이터 보호에 강점을 가집니다.

### 결론
Firebase와 AWS는 각기 다른 프로젝트 요구 사항과 예산, 팀의 기술 수준에 따라 선택해야 합니다. Firebase는 신속한 개발이 필요한 소규모 프로젝트에, AWS는 대규모 및 복잡한 프로젝트에 적합합니다.



# ⭐️NTP (Network TimeProtocol) 서버

### NTP (Network Time Protocol) 개요

NTP(Network Time Protocol)는 네트워크를 통해 컴퓨터 시스템 간의 시간을 동기화하는 프로토콜입니다. 1980년대에 David L. Mills에 의해 개발된 NTP는 오늘날 인터넷과 로컬 네트워크에서 널리 사용되고 있으며, 시간이 지남에 따라 다양한 개선과 업데이트가 이루어졌습니다.

### NTP의 동작 원리

NTP는 서버와 클라이언트 간의 시간 정보를 주고받아 시간을 동기화합니다. NTP 서버는 정밀한 원자 시계 또는 GPS를 통해 정확한 시간을 유지하며, 클라이언트는 주기적으로 NTP 서버에 접속하여 시간 정보를 갱신합니다. 이를 통해 네트워크 내의 모든 시스템이 동일한 시간 기준을 유지할 수 있게 됩니다.

### NTP 계층 구조

NTP는 계층 구조를 가지며, 각 계층은 Stratum으로 불립니다. Stratum 계층은 다음과 같습니다:

- **Stratum 0**: 원자 시계, GPS 등 절대 시간을 제공하는 장치. 직접 네트워크에 연결되지 않고, 고도로 정밀한 시간 원천입니다.
- **Stratum 1**: Stratum 0 장치와 직접 연결된 NTP 서버. 이 서버들은 높은 정확도의 시간을 제공하며, 종종 여러 Stratum 1 서버 간의 상호 동기화도 이루어집니다.
- **Stratum 2**: Stratum 1 서버와 동기화된 서버들. 이러한 서버들은 클라이언트에 대한 시간 서비스를 제공하면서 Stratum 1 서버로부터 주기적으로 시간을 갱신합니다.
- 이와 같은 방식으로 Stratum 15까지 존재합니다. Stratum 숫자가 높을수록 시간의 정확도가 낮아지지만, 네트워크 상의 시간 동기화를 보다 넓은 범위로 확장할 수 있습니다.

### NTP 동기화 과정

NTP의 동기화 과정은 다음과 같습니다:

1. 클라이언트가 NTP 서버에 시간 요청
2. NTP 서버가 현재 시간 정보를 클라이언트에 전송
3. 클라이언트가 서버로부터 받은 시간을 기반으로 자신의 시간을 조정
4. 주기적으로 NTP 서버에 접속하여 시간 갱신

NTP는 이러한 과정을 통해 밀리초 수준의 높은 정확도로 시간을 동기화할 수 있습니다. 또한, NTP는 네트워크 지연을 계산하여 더욱 정밀한 시간 조정을 가능하게 합니다.

### NTP의 중요성

정확한 시간 동기화는 다양한 분야에서 매우 중요합니다. 예를 들어:

- **네트워크 보안**: 로그와 이벤트 시간의 정확성을 보장. 이를 통해 보안 이벤트의 추적과 분석이 정확하게 이루어질 수 있습니다.
- **금융 거래**: 거래 시간의 정확성을 보장. 금융 시장에서의 거래 기록은 매우 정밀한 시간이 필요하며, 이를 통해 투명성과 신뢰성을 유지할 수 있습니다.
- **분산 시스템**: 시스템 간의 동기화 유지. 분산된 시스템에서의 데이터 무결성과 일관성을 보장하는 데 중요한 역할을 합니다.
- **과학 및 연구**: 천문학, 물리학 등 다양한 분야에서 실험과 관측 데이터의 정확한 시간 기록이 필수적입니다.

### 주요 NTP 서버

다양한 NTP 서버가 존재하며, 그 중 몇 가지 주요 서버는 다음과 같습니다:

- **pool.ntp.org**: 분산된 NTP 서버 풀. 전 세계 여러 서버로 구성되어 있으며, 사용자는 지리적으로 가까운 서버와 연결됩니다.
- **time.nist.gov**: 미국 국립표준기술연구소(NIST)에서 운영하는 서버. 고도의 정확성을 제공하며, 많은 공공 및 민간 기관에서 사용됩니다.
- **time.windows.com**: 마이크로소프트에서 제공하는 NTP 서버. 윈도우 운영 체제에서 기본적으로 사용되며, 쉽게 설정할 수 있습니다.

### 결론

NTP는 네트워크 상의 모든 장치가 정확한 시간을 유지하도록 돕는 중요한 프로토콜입니다. 다양한 분야에서 시간의 정확성을 보장하기 위해 NTP를 사용하며, 정확한 시간 동기화는 시스템의 신뢰성과 안정성을 높이는 데 기여합니다. NTP를 통해 네트워크 보안, 금융 거래, 분산 시스템 운영 등에서 높은 정확도와 일관성을 유지할 수 있습니다. 이는 현대 사회의 기술적 기반을 더욱 견고하게 만들며, 효율성과 신뢰성을 동시에 제공합니다.

# ⭐️ESP32실습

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

# 리뷰
실습했던 것 중에 가장 재밌던 실습이었으며 직관적으로 보이는 led display가 흥미를 더 이끌어준 것 같습니다. 이번 실습을 통해서 아두이노의 잠재력에 대해 더 알 수 있었던 것 같으며 Firebase와 aws에 대해 더 지식을 쌓은 것 같습니다.


