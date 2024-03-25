* 목차
  * ESP32 Board 외장 Led제어
    * LED 제어
    * 밝기 조절
    * 버튼 상태
  * 메모

# ESP32 Board 외장 Led제어
[ESP32 Devkit은 34, 35, 36, 39 제외한 모든 핀을 디지털 출력으로 사용할 수 있습니다.]

## ESP32에서 디지털 출력을 사용하여 LED를 켜고 끄는 예제를 실행해 봅시다.

<p>
<img width="361" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/8b3eac3a-d7d8-4982-a87f-7371b3dff293">
</p>
<p>
LED 모듈과 점퍼 케이블로 ESP32 , ESP32 확장 실드를 연결해 줍니다.   

(-, +, S -> 사진과 다르게 S, V, G 로 적혀 있을 수 있습니다.)
</p>
<p>
<img width="640" alt="스크린샷 2024-03-22 오후 10 53 56" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/16eea8ad-34d0-4db5-be69-3dc776da9b4a">
</p>


https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/eda6422e-48c2-4da1-9f9c-6df85dcf8c19

## ESP32에서 디지털 출력을 사용하여 LED의 밝기를 조절하는 예제를 실행해 봅시다.

<p>
<img width="640" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f54d606c-0abf-456b-8999-38d7f312dfd2">
</p>

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4c497b1c-1472-42e7-994b-430713505e67

## ESP32에서 디지털 출력과 버튼을 사용하여 LED를 켜고 끄는 예제를 실행해 봅시다.
<p>
<img width="486" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/e67834f5-2172-49cd-9244-39f9c611727a"></p>

<p>
<img width="741" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/abd08618-a0de-46c7-a2ad-3ba405be29fe">
</p>

https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/0f1385df-0510-4ee2-841e-7788ab3cd358

## 메모
### GND
* 접지(GROUND)라고 한다.   
일종의 전기의 기준점이라고 생각하면 된다.
PCB에서의 GND의 역할은 '공통 접지'라고 합니다. 서로 연결되는 신호의 기준점을 일치시킴으로써 정확한 신호를 주고받기 위하여 사용하는 것이다.

### PWM
* PWM은 디지털 신호 중 특정한 형태를 띈 신호를 일컷는 용어이다.   
이 PWM은 회로제어에 다양한 용도로 활용되고 있다.   
PWM을 사용하면 디지털 신호가 입력 될지라도 아날로그 신호와 유사한 효과를 낼 수 있다.
   
* PWM 는 pulse width modulation(펄스 폭 변조) 의 약어로
이름 그대로 보내주는 펄스의 폭을 변경하며넛 밝기를 조정하는 방법입니다.

## DAC
* DAC 는 digital to analog convert 의 약자로 
디지털 신호를 아날로그 값으로 변경하는 장치를 뜻합니다.   
즉 신호를 주면 그 신호에 해당하는 전압값으로 출력하는 방식의 장치입니다.
이는 PWM처럼 시간의 변화등을 이용하는 것이 아닌 실제 밝기를 조절하는 방식입니다.

## PWM / DAC 차이
* DAC는 PWM과 다르게 아날로그 신호를 직접 출력합니다.   
입력 기준 전압(별도 설정 없는 경우 우노에서는 5V 전원 전압)을 DAC의 분해능으로 나누어 출력해 줍니다.
12bit DAC는 5V를 4096단계로 나누어 약 1.22mV 단위로 전압을 변경해 줄 수 있습니다.

## ADC
* ADC란 Analog-to-digital converter의 약자이다.   
즉 연속적인 analog 신호를 0과 1로 discrete하게 구성된 digital 신호로 변환하는 칩(I/C)이다.    
아래 그림은 아주 간단하게 표현된 ADC의 동작 과정이다.    
아날로그 신호가 들어와서, 결국 0과1로 구성된 디지털 신호로 바뀌게 된다. 

## 현재 실습중인 ESP32 구성

<img width="728" alt="스크린샷 2024-03-25 오후 6 11 18" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/ca4ed5b6-eb3f-402d-8189-abf8d0b52cb9">
