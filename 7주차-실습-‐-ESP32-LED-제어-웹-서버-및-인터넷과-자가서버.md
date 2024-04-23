* 목차
  * ESP32실습
     * LED 제어 웹 서버

  * 인터넷과 자가 서버   
    * 공유기 
    * 포트포워딩
      1. 포트
    * 사설ip, 공인ip

# ESP32실습 
* LED 제어 웹 서버

먼저 라이브러리 ESPAsyncWebSrv를 설치해 줍니다.   
<img width="500" alt="화면 캡처 2024-04-23 211015" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4928258c-d8a3-4dcf-b93a-4b96e3f461fd">   

코드를 입력해줍니다.   

<img width="765" alt="KakaoTalk_20240423_204211932_01" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/2650aa48-c94c-4c31-920a-eed424a76a20">
<img width="676" alt="KakaoTalk_20240423_204211932_02" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/c53af7b3-0b97-410a-89cc-2260da634bef">
<img width="633" alt="KakaoTalk_20240423_204211932_03" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f892d073-994e-4430-a939-f6fc6e855468">

다음 시리얼 모니터에 나온 ip주소를 인터넷에 입력합니다

<img width="500" alt="KakaoTalk_20240423_204211932" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a1d4abec-68ef-4745-b32d-689626f77915">

다음 화면이 출력되는 것을 확인할 수 있습니다.

<img width="380" alt="KakaoTalk_20240423_204211932_04" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aa795e12-f9d2-4975-9fee-9f63d7a34ddb"><img width="267" alt="KakaoTalk_20240423_204211932_05" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a9ec37f1-b041-4dbd-8347-8338dd81dad2">

on 을 눌렀을 시 불빛이 나오고 off를 눌렀을시 불이 꺼지는 것을 확인할 수 있습니다.

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/58f7162f-360f-4582-965f-b21b4cec50d9

웹 브라우저를 통해 각 경로로 접속하여 GPIO 핀의 상태를 제어할 수 있으며,    
웹 페이지는 이 상태 변경을 반영하여 text/plain 사용자에게 표시해 주는 코드를 실행해 보겠습니다.

<img width="500" alt="KakaoTalk_20240423_204211932_07" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/35fd8697-ef4f-4394-ac1e-88ac9e4962fe">

<img width="500" alt="KakaoTalk_20240423_204211932_08" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7d4cc745-fbe7-46f3-bb4b-41e34994f68f">

결과는 전과 다르게 아래처럼 출력되는 것을 확인할 수 있습니다.   
<img width="275" alt="KakaoTalk_20240423_204211932_06" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/151b646c-5124-494e-afff-4efeabb1c825">   

* DH11 온습도 제어하기

<img width="416" alt="회로도" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6ac3d579-7119-4370-9467-0b4f8618a85d">\

먼저 DHT라이브러리를 설치해 줍니다

<img width="160" alt="3-1" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/2250c1b1-336c-453d-bbe2-95bf37e27701">

코드를 입력해준 후

<img width="415" alt="3-2" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b2186ebb-19ad-4c84-b7e1-941a2bb7e8b1">

결과값을 확인하면 아래와 같은 결과가 나타납니다.
   
<img width="183" alt="캡처" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a855bb6b-bd91-4b2b-9380-84d5b79f55ae">



# 인터넷과 자가 서버   
* 공유기 
* 포트포워딩
* 사설ip, 공인ip

