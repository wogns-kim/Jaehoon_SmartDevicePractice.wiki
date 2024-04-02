* 목차
  * ESP32실습
    * ESP32 Board 블루투스 실습(클래식 방식 데이터 송수신)   
스마트폰과 연결

    * BLE 방식 데이터 송수신   
(BLE를 통해 RGB LED의 색을 바꾸는 예제)   

  * 무선 통신 
  * 블루투스 기술 개요   
  * 메모

(samsung, Bluetooth) 
# ESP32실습
### ESP32 Board 블루투스 실습(클래식 방식 데이터 송수신)   
스마트폰과 연결   

<img width="880" alt="화면 캡처 2024-04-01 005833" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/2a0349a8-c4bc-41f1-be49-4e1d2b2c4fc4">   

먼저 코드를 입력해 준 후

<img width="237" alt="bluetooth" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/3495061a-a486-4fbb-b7fc-eb21e357b111">  
 
   > 위 실습은 안드로이드 핸드폰 기준으로 실습을 진행하는점 알려드립니다.   

playstore를 통하여 serial bluetooth terminal를 설치해줍니다   

<img width="390" alt="스크린샷 2024-04-02 오후 3 05 29" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/1d56b4cc-71d4-4356-899b-23ac06687b86">


 
설치 후 블루투스에 들어가 esp32보드를 확인해줍니다.   
<img width="442" alt="스크린샷 2024-04-02 오후 3 15 16" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/0cc18d3b-7203-44d9-b557-46702a4883d6">

<img width="412" alt="스크린샷 2024-04-02 오후 3 11 31" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b97e3253-a69e-42c1-a942-0cc59b9de668">


어플에 들어가 확인해 보시면 수신이 되시는 것을 확인하실 수 있습니다.  
ESP32 -> 스마트폰 또는.  
스마트폰 -> ESP32 채팅을 할 수 있다는 점을 확인하실 수 있습니다.   

> 간혹 시리얼 모니터에서 글씨가 Error 나시는 분들은.  
> > 115200 baud로 바꾸신다면 Error가 해결되며 잘 나오는 것을 확인하실수 있습니다.
<img width="568" alt="스크린샷 2024-04-02 오후 3 17 35" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/bcfa2e4e-37cd-4f98-bb95-14699b6f31e0">
<img width="568" alt="스크린샷 2024-04-02 오후 3 20 23" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/973a306f-a1a3-45b5-b309-4e67519db259">

### BLE 방식 데이터 송수신
<img width="568" alt="스크린샷 2024-04-02 오후 3 23 58" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/8a77dfb8-cb7f-4927-ba9e-35757ff08423">
<img width="568" alt="스크린샷 2024-04-02 오후 3 24 09" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/17e2ed16-4c48-4234-951a-932d05d0af5f">
<p>코드를 작성해 준 후 결과값을 확인하면</p>



https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/c4755571-d45e-4411-9305-005c472db311

### BLE통신을 이용한 RGB제어 하기
<img width="627" alt="스크린샷 2024-04-02 오후 3 45 06" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b41b2e38-44fa-44cb-bb82-54fc98bc0b0c">

<img width="627" alt="스크린샷 2024-04-02 오후 3 45 20" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/376b4208-9e94-4b68-949e-3e5b2e81bf7e">
<img width="627" alt="스크린샷 2024-04-02 오후 3 46 35" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/2775974d-bbbf-4a00-a78e-851a8e2f2d10">


<p>코드를 작성해 준 후</p>

<img width="253" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/44dd53d0-cd68-40d3-9803-e42cbc9a68f2">.  


nRF Connect for Mobile 를 다운로드 해줍니다.   

<img width="253" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/3cece6f2-73cd-4d5a-af57-d354afa916f9">.  

잘 연결이 되어있다면 Unknown Service를 연결해줍니다.

<img width="253" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aa0d7a9b-095e-46ec-a89d-df425e0b032f">.  

TEXT(UTF-8)을 클릭해 주시고.  

<img width="253" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/73961ca4-9b0d-4773-b4e9-d36d61be6942">.  

write value 값을 255,0,0으로 맞춰주신다면.  
<img width="253" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/198a0f56-4bce-4695-aada-0af7a286d5a9">.  
빨간색으로 색깔이 변화는 결과 값을 확인하실수 있습니다.

# 무선통신
**무선통신**이란 전자기파를 이용한 통신 방법과 사람의 가청주파수를 넘는 초음파 영역을 이용한 통신 방법으로,    
일반 신호를 고주파와 합성하여 전파를 통해 전송하고 수신 측 에서 이렇게 받은 고주파 신호를 처리하여 다시 원래의 신호로 바꾸는 방법을 말한다.
> 역사
> > 아프리카 원주민의 연기 신호, 조선시대의 봉화와 같은 고전 통신 방식도 무선통신이며,   
전신, 전화와 같은 유선 통신에 대비되는 개념으로서의 무선통신은 모스 부호를 이용한 무선 전신이 시초이다.


# 블루투스 기술 개요

블루투스는 스웨덴의 통신 장비 회사인 에릭슨이 1994년 시작한 무선 기술 연구를 시작으로,    
비영리 단체 ‘블루투스 SIG(Special Interest Group)’을 통해 1998년 본격적으로 개발됐습니다.   

블루투스라는 명칭은 10세기경 스칸디나비아 지역을 통일한 덴마크와 노르웨이 국왕 ‘하랄드 블로탄 고름손(Harald Blåtand Gormsen)’의 별명에서 나온 것인데요.    
‘블루투스 SIG’가 자신들이 개발한 근거리 무선통신기술이 하나의 무선 기술 규격으로 통일되기를 바라며 공식명칭을 블루투스로 정했다는 비하인드 스토리가 있습니다.

> 블루투스는 산업, 과학, 의료용으로 할당된 ISM(Industrial Scientific and Medical) 주파수 대역인 **2402~2480MHz** 범위에 있는 총 **79**개의 채널을 사용합니다.    
ISM은 전 세계가 공통적으로 할당된 주파수이기 때문에 전파 사용에 대한 허가를 받을 필요가 없는 영역대인데요.    
이러한 이유로 시스템간의 전파 간섭이 생길 우려가 있어 블루투스는 주파수 호핑 방식을 취하고 있습니다.    

> > 주파수 호핑이란 많은 수의 채널을 특정 패턴에 따라 빠르게 이동하며 데이터를 조금씩 전송하는 기법입니다.    
즉, 블루투스는 할당된 79개 채널을 1초당 1,600번 호핑해 전파 간섭을 최소화하고 있는 것이죠.

# 메모
## PAN이란?
개인 영역 네트워크(PAN)는 사용자와 가까운 영역 내에서 전자 장치를 연결합니다.    
PAN의 크기는 몇 센티미터에서 몇 미터까지입니다.    
PAN의 가장 일반적인 실제 사례 중 하나는 블루투스 이어피스와 스마트폰 간의 연결입니다.    
PAN으로는 랩톱, 태블릿, 프린터, 키보드 등의 컴퓨터 장치를 연결할 수도 있습니다.
## WPAN란?
무선 개인 영역 네트워크(WPAN)는 전선이나 케이블을 사용하지 않고 연결된 장치 그룹입니다.    
오늘날 일상적인 사용을 위한 대부분의 PAN은 무선입니다.    
WPAN에는 블루투스 등의 근거리 무선 연결 프로토콜이 사용됩니다.   
블루투스 등의 단거리 무선 프로토콜은 5~10미터보다 먼 거리에서 효율적이지 않으므로    
WPAN의 범위는 일반적으로 매우 좁습니다.
## LAN이란?
LAN(근거리 통신망)은 일반적으로 같은 건물 내에 있는 작은 지리적 영역 내에 포함된 네트워크입니다.    
가정용 WiFi 네트워크와 소규모 비즈니스 네트워크는 LAN의 일반적인 예입니다.
 > **LAN은 어떻게 작동하나??**  

  >>  대부분의 LAN은 라우터라는 중앙 지점에서 인터넷에 연결됩니다.   
홈 LAN은 종종 단일 라우터를 사용하는 반면,    

  >> 더 큰 공간의 LAN은 보다 효율적인 패킷 전달을 위해 네트워크 스위치를 추가로 사용할 수 있습니다.   
LAN은 네트워크 내의 장치를 연결하기 위해 거의 항상 이더넷이나 WiFi를 사용하거나 둘 모두를 사용합니다.  
  
   >>이더넷은 이더넷 케이블을 사용해야 하는 물리적 네트워크 연결용 프로토콜입니다.   
 WiFi는 전파를 통해 네트워크에 연결하기 위한 프로토콜입니다.   

   >>서버, 데스크톱 컴퓨터, 랩톱, 프린터, IoT 장치, 게임 콘솔 등 다양한 장치를 LAN에 연결할 수 있습니다.    
사무실에서, LAN은 내부 직원이 연결된 프린터 또는 서버에 대하여 공유 액세스를 이용하는 데 자주 사용됩니다.

## LAN과 WAN의 차이점은?
**WAN**, 즉 광역 네트워크는 연결된 LAN의 모음입니다.    
이는 로컬 네트워크의 광범위한 네트워크입니다.    

WAN은 모든 규모가 될 수 있으며, 수천 마일 규모일 수도 있습니다.   
 WAN은 주어진 영역으로 제한되지 않습니다.

## 2.4GHz, 5GHz의 주파수 차이
 **2.4GHz**의 범위는 2.4~2.462GHz이고, 그 사이의 5MHz마다 하나의 채널이므로 총 11개의 채널이 있습니다.   
 2.4GHz에 사용할 수 있는 채널은 11개이지만, 예를 들어 802.11b는 RF 대역폭에 22MHz를 필요로 하므로 실제로 서로 겹치거나 간섭하지 않는 채널은 3개뿐입니다.   

**5GHz**의 범위는 5.180 ~ 5.850GHz이며 역시 5MHZ마다 각 채널이 분리되어 있으므로 사용할 수 있는 채널은   
36~165개입니다. 그러므로 892.11ac의 160MHz 대역폭 요건을 충족할 수 있습니다.



