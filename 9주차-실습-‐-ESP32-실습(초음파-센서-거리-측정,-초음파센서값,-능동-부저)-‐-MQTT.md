* 목차
  * ESP32실습
     * 초음파 센서 거리 측정
     * 초음파 센서 값 Publish
     * 능동 부저 Subscriber 
  * HTTP
  * MQTT  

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

##  능동 부저 Subscriber 

먼저 코드입니다.   

<img width="493" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ffeba1aa-73b9-4d07-9809-a9d95fffcc52">  

결과값 입니다.

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/9d3f45c1-57e9-4c4d-94b9-811ead63a52a


