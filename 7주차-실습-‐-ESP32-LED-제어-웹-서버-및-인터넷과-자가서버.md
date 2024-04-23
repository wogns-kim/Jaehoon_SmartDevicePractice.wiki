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
## 공유기   
 
 공유기는 여러 장치가 하나의 인터넷 연결을 공유할 수 있도록 하는 장치입니다. 무선 및 유선 연결을 지원하며, 보안 기능과 트래픽 관리 역할도 합니다.   
 최적의 성능을 위해 위치와 보안 설정이 중요합니다.   

 공유기는 여러 장치가 인터넷에 연결될 수 있도록 공인 IP와 사설 IP를 연결하는 역할을 합니다.    
 주로 가정이나 소규모 사무실에서 사용되며, 유선 및 무선(Wi-Fi) 네트워크를  
 제공합니다. 포트포워딩, NAT, 보안 설정 같은 기능을 통해 내부 네트워크를 관리하고 외부 인터넷과 통신합니다.
 

##  포트포워딩   
![image](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aabfb824-d800-425c-a027-45d6a1627867)

외부에서 들어올 수 있도록 개인 네트워크에 있는 라우터(인터넷 공유기) 또는 방화벽에 포트를 엽니 다. 포트 매핑이라고도 하는 것은 외부에 접근 가능 한 포트를 연 다음 내부 포트로 들어오는 요청을 적절한 서버/장치로 최적의 경로를 선택하도록 구성됩니다. 

> 80포트는 컴퓨터 네트워킹에서 웹 트래픽에 일반적으로 사용되는 포트입니다. HTTP(하이퍼텍스트 전송 프로토콜)는 웹 브라우저와 웹 서버 간의 기본적인 통신 프로토콜이며, 80포트는 기본적으로 HTTP 트래픽을 전달하는 데 사용됩니다.

> > > [출처] [포트 포워딩(Port Forwarding) 란?](https://blog.naver.com/whiteyeti/222698658447)|작성자 [whiteyeti](https://blog.naver.com/whiteyeti)


 ## 사설ip, 공인ip   
![IP2](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6d22dcdf-ea8a-49d6-b9c8-8133e61f883a)




사설 IP: 내부 네트워크에서 사용되는 IP 주소입니다. 로컬 통신에 사용되며, 외부 인터넷에서는 직접 접근할 수 없습니다. 범위는 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16입니다. 공유기 내에서 여러 장치에 할당됩니다.

공인 IP: 인터넷에 직접 연결되는 IP 주소로, 전 세계적으로 고유합니다. 인터넷 서비스 제공 업체(ISP)가 할당하며, 외부에서 직접 접근이 가능합니다.

차이점: 사설 IP는 내부 네트워크용이며, 공인 IP는 인터넷 연결을 위해 사용됩니다. 사설 IP는 NAT를 통해 공인 IP와 연결되고, 보안 측면에서 더 안전합니다. 공인 IP는 직접 노출되어 잠재적인 보안 위험이 있을 수 있습니다.

