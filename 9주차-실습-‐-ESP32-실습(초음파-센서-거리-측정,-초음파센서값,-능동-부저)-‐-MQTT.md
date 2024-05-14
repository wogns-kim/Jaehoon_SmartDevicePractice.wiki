* 목차
  * ESP32실습
     * 초음파 센서 거리 측정
     * 초음파 센서 값 Publish
         >  추가 설명
     * 능동 부저 제어  
     * 능동 부저 Subscriber 
  * MQTT
  * HTTP
  * IoT(사물인터넷) 무선 통신 프로토콜 

## 초음파 센서 거리 측정   

먼저 코드입니다.

<img width="581" alt="실습1" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/654f5677-ddf9-4fee-9f5a-d97563ebc3a8">.  

**결과값**

<img width="416" alt="실습2" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/da03c972-a632-44cd-b143-eab9d8d8c142">

## 초음파 센서 값 Publish

먼저 라이브러리를 설치해줍니다.   

<img width="258" alt="3" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/83c6b11c-d7d9-4d5c-a95e-1ac146566059">  

다음은 코드 입니다.   

<img width="500" alt="1번스크린샷" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/78d7401c-d546-4921-9f0a-378ff7bdf08b"><img width="500" alt="2번스크린샷" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/fd29f2f0-ccfd-4785-a710-c1e37ca14a59"><img width="500" alt="3번스크린샷" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/20aa15b6-4a09-423e-9984-e210a2fb631a
">


(이번 실습은 iPhone 기준으로 설명하는 점을 양해 부탁드립니다.)
1. IoT MQTT Panel 이라는 어플을 다운로드 해줍니다.   

<img width="378" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/0082cd62-5d6c-4dd2-aa76-1c94cbfda5ec">

2. 어플을 킨 후 화면 입니다.   

<img width="380" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7a1e262c-cb6b-45d9-9a92-d8c92f939677">

3. SETUP A CONNECTION을 클릭 후 값을 설정해줍니다.

<img width="388" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/66ff8f37-8aba-4e65-be6c-c5a10df8e673">

4. 다음으로 pannel 을 추가해줍니다.

<img width="396" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/3d04ae59-1218-4df9-a12d-2355624183f6">  

**결과값**.  

<img width="411" alt="2번째 실습 해야징" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/09aaa275-22fd-48d0-b922-0f2139cc1772">  


<img width="392" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aeffa14c-6287-4a8e-b7f6-aee4ccb95904">     

> 손을 센서에 감지 시켰을때 센서 값이 바뀌는 것을 확인할수있습니다.   


https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ce8c4ed3-80b7-4a19-b2fa-480548f14879

> 추가 설명

1. `WiFiClient` 및 `PubSubClient` 객체:
   - `WiFiClient`는 ESP32가 Wi-Fi 네트워크에 연결하고 통신할 때 사용하는 클래스입니다.
   - `PubSubClient`는 MQTT 프로토콜을 사용하여 메시지 브로커와 통신할 때 사용되는 클래스입니다.    
이는 MQTT 통신이 Wi-Fi를 통해 이루어질 것임을 의미합니다.

2. `reconnect()` 함수:
   - 이 함수는 MQTT 브로커에 연결을 시도합니다. 연결이 실패하면 주기적으로 다시 시도합니다.
   - 랜덤한 클라이언트 ID를 생성하여 브로커에 연결합니다. 이 클라이언트 ID는 브로커에 고유한 식별자로 사용됩니다.
   - 연결에 실패하면 실패 이유를 표시하고, 일정 시간(여기서는 5초) 후에 다시 시도합니다.

3. 센서 값을 읽고 MQTT로 전송하는 부분:
   - 일정한 간격(여기서는 1초)으로 센서 값을 읽고 MQTT 메시지로 변환하여 브로커에 발행합니다.
   - 초음파 센서 값을 읽어와 MQTT 메시지로 변환한 후, 지정된 주제("user1/esp32/ultra")로 메시지를 발행합니다.

4. `loop()` 함수의 메시지 전송 부분:
   - 이 부분은 위의 코드와 동일한 작업을 수행하지만, 더 간단한 형태로 표현되었습니다.
   - 마찬가지로 시간을 체크하여 일정 간격으로 메시지를 전송하며,    
초음파 센서 값을 읽어와 MQTT 메시지로 변환하여 브로커에 발행합니다.
   - 이전과 같이 지정된 주제("user1/esp32/ultra")로 메시지를 발행합니다.


##  능동 부저 제어 

먼저 코드입니다.   

<img width="493" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ffeba1aa-73b9-4d07-9809-a9d95fffcc52">  

결과값 입니다.

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/9d3f45c1-57e9-4c4d-94b9-811ead63a52a

## 능동 부저 Subscriber 

먼저 코드 입니다.  

<img width="500" alt="1번입니다" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/2ead89d9-01aa-41fc-a2f9-04dcf5b71cf3">
<img width="500" alt="2번입니다" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/3c0a4db5-386a-4dbd-bf28-a797144a961a">
<img width="350" alt="3번입니다" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ff2efa22-17ff-48ca-8869-ed1665e42efd">

다시 어플로 돌아온 후.    
1. Add a new dashboard 를 클릭하여 줍니다.   

<img width="430" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4d5a2745-4eeb-42a9-8400-6ac950f1527b">.  

2. dashboard 이름을 설정해준 뒤 CREATE를 클릭하여 생성해줍니다.   


<img width="393" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/c59fab91-b3ef-4de2-af9c-003ebc4c3c11">.  

3. 생성된 dashboard 에 들어간 뒤 ADD PANEL를 클릭하여 줍니다.   

<img width="390" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/52d07a9b-b0ab-4db1-ba1a-6768aa675ca9">   

4. Panel name, Topic, payload of/off 및 USE icon switch를 클릭 및 설정하여 줍니다.   
   
 
<img width="398" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/23147553-7f32-43c1-bc5c-f25e27049b10">.  

5. 마지막으로 버튼을 클릭하여 준다면.
<img width="392" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6e1fb2cd-6d69-4e54-81d2-eb9c356b8100">

**버튼 클릭시 결과값**.  

<img width="500" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/66cdc9a8-a6b6-4370-9ffb-1a5ef499cc91">

## MQTT.  

<img width="683" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6b2840ca-cd2a-488d-a070-11620b43f6e1">   

⭐️ **MQTT**    

는 'Message Queuing Telemetry Transport'의 약자로, 경량 메시징 프로토콜로서 IoT 및 M2M 통신에 주로 사용됩니다. 이 프로토콜은 작은 헤더 크기와 최소한의 대역폭을 사용하여 자원 제한적인 환경에서도 효율적으로 동작하며,발행/구독 패턴을 통해 데이터를 효율적으로 분배하고 관리할 수 있습니다.    
또한 유연한 토픽 구조와 다양한 QoS(Quality of Service) 수준을 제공하여 신뢰성 있는 데이터 전송을 보장합니다.    
이러한 특징으로 MQTT는 다양한 응용 분야에서 널리 사용되고 있으며, 간편하고 효율적인 데이터 교환을 위한 표준으로 자리 잡고 있습니다.

⭐️ **MQTT-Broker**  
 
MQTT 브로커는 MQTT 프로토콜을 기반으로 동작하는 중앙 집중식 서버입니다. 이 브로커는 MQTT 클라이언트 간의 통신을 중개하고 관리하여 메시지를 수신하고 전달합니다. 발행자(Publisher)가 보낸 메시지는 브로커에게 발행되며, 해당 메시지를 관심 있는 구독자(Subscriber)에게 전달합니다.    
또한 브로커는 클라이언트의 연결을 관리하고, QoS(Quality of Service) 수준을 조절하여 메시지의 신뢰성을 보장합니다. 이러한 MQTT 브로커는 온라인 서비스나 자체 호스팅된 서버에서 실행될 수 있으며, Eclipse Mosquitto, EMQX, HiveMQ와 같은 다양한 소프트웨어로 제공됩니다.

## HTTP. 
![1*GQguunre4EAnq6tYwoCfUg](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/3998d7ad-1153-4828-9396-5acb8282ef81)
  
⭐️**HTTP**  
(하이퍼텍스트 전송 프로토콜)는 클라이언트와 서버 간의 통신을 위한 인터넷 프로토콜로, 클라이언트가 웹 브라우저를 통해 서버에 요청(Request)을 보내면 서버는 이에 대한 응답(Response)을 제공하여 웹 페이지, 이미지, 동영상 등의 다양한 리소스를 전송하며, 이를 통해 웹 서비스, 애플리케이션 인터페이스(API), 데이터 전송 등 다양한 용도로 활용됩니다.

⭐️**HTTP & HTTPS 의 차이**  
HTTP(하이퍼텍스트 전송 프로토콜)는 인터넷에서 데이터를 주고받는 데 사용되는 표준 프로토콜로, 데이터를 평문으로 전송하기 때문에 보안적인 취약점이 있습니다. 반면 HTTPS(하이퍼텍스트 전송 프로토콜 보안)는 HTTP의 보안 버전으로, SSL 또는 TLS 프로토콜을 사용하여 데이터를 암호화하고 안전한 통신을 보장합니다. 이로써 중요한 정보의 안전한 전송을 보장하고, 중간자 공격과 데이터 도난으로부터 사용자를 보호합니다.

## IoT(사물인터넷) 무선 통신 프로토콜     

![iot-protocol](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f053df4f-29dc-4cbf-bb3c-8cdd84a708e7)  

⭐️**IoT(사물인터넷)**.  
인터넷에 연결된 다양한 디지털 장치들이 데이터를 수집, 교환, 분석하고 상호 작용하는 기술을 의미합니다. 이 기술은 센서, 장치, 소프트웨어, 네트워킹 기술을 결합하여 생활의 다양한 영역에서 효율성, 편의성, 안전성을 향상시킵니다.    
예를 들어, 스마트 홈에서는 온도 조절, 보안 시스템, 조명 등을 IoT 기기를 통해 제어할 수 있습니다. 또한 산업 분야에서는 생산 라인의 모니터링 및 자동화, 스마트 농업에서는 작물의 모니터링 및 관리 등 다양한 응용이 이루어지고 있습니다. IoT는 현재와 미래의 많은 산업 및 생활 분야에서 중요한 역할을 하고 있으며, 계속해서 발전하고 확장될 전망입니다.


***


1. **Wi-Fi**: 일반적으로 사용되는 무선 네트워킹 기술로, 인프라스트럭처 모드에서 기존 Wi-Fi 라우터에 연결하여 데이터를 전송합니다. IoT 장치가 네트워크에 직접 연결되어야 하며 전력 소비량이 많을 수 있습니다.

2. **Bluetooth**: 짧은 거리 통신에 적합한 무선 기술로, 주로 주변 기기 간의 데이터 전송에 사용됩니다. Bluetooth Low Energy(BLE)는 저전력 통신을 지원하여 배터리 수명을 연장하고, IoT 센서 및 액추에이터와 같은 장치들 간의 통신에 널리 사용됩니다.

3. **Zigbee**: 저전력 네트워크를 구축하는 데 사용되는 무선 통신 프로토콜로, 주로 집 안의 작은 장치들 간의 통신에 사용됩니다. 주로 스마트 홈 및 산업 자동화 분야에서 활용됩니다.

4. **Z-Wave**: IoT 기기 간의 통신을 위해 설계된 저전력 무선 프로토콜로, 스마트 홈 및 빌딩 자동화 분야에서 널리 사용됩니다. Zigbee와 유사하지만 주파수 대역과 프로토콜 구조가 다릅니다.

5. **LoRaWAN**: 장거리 통신을 위한 저전력 무선 프로토콜로, 주로 원격 지역 또는 대규모 IoT 네트워크에서 센서 및 장치 간의 통신에 사용됩니다.

6. **NB-IoT(Narrowband IoT)**: 셀룰러 네트워크를 기반으로 하는 저전력 네트워크 표준으로, 대규모의 IoT 디바이스들을 저렴하게 연결하는 데 사용됩니다.


