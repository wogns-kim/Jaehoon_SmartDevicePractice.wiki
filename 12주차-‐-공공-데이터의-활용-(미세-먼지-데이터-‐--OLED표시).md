* 목차
  * ESP32실습
     * 미세 먼지 데이터를 받아 OLED 표시
     * OLED display에 미세먼지 상태 표시
     * 리뷰

# ESP32실습
## ⭐️ 미세 먼지 데이터를 받아 OLED 표시

먼저 공공데이터포털에 접속하여 가입 및 로그인 합니다.

![화면 캡처 2024-05-29 140659](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b174ac0d-f6af-4d15-a568-bae9e869b24b)

“한국환경공단_에어코리아_대기오염정보”라는 Open API 데이터를 활용해 보겠습니다.

![화면 캡처 2024-05-29 141156](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/bf4a19c3-b336-4cca-bfd2-88e64fe70131)

활용신청 버튼을 클릭 후 스크롤을 내려 활용 목적을 입력합니다.   
저는 연구를 선택 후 ESP32 개발 로 적어주었습니다.

![화면 캡처 2024-05-29 141329](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/0bfd28a4-0929-4379-8844-14ebae24f572)

라이센스 표기 동의 후, 활용신청 버튼을 클릭합니다.   
이 챕터에서는 측정소별 실시간 측정정보 조회를 사용할 것입니다.

![화면 캡처 2024-05-29 141522](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/4df34f80-d6e6-40e9-991a-45aa9c8be848)

승인이 완료되면 “일반 인증키”가 발급된 것을 확인할 수 있습니다. 이 값은 ESP32
에서 활용하게 되므로 복사해 둡니다.

![화면 캡처 2024-05-29 141824](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/fade53b8-5ae3-497d-b037-e42886579d6a)

1. "3.측정소별 실시간 측정 정보" 조회 클릭 후 
2. serviceKey에 복사해 둔 일반 인증키를 붙여 넣기   
3. numOfRows는 100에서 1로 변경 후 
4. 미리 보기 버튼을 클릭

![화면 캡처 2024-05-29 142237](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/48f1a10d-6e28-4f55-a829-981491320435)

미리 보기 클릭시 출력되는 화면입니다.   
이 챕터에서는 <pm10Value, dataTime, pm10Grade>를 활용할 예정입니다.

![화면 캡처 2024-05-29 142509](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/dfc2ee36-0abe-4e37-97a3-ee562a6e1b74)

미세먼지 데이터의 단계는 좋음, 보통, 나쁨, 매우 나쁨 4개의 등급이 있습니다.   
이러한 등급을 이미지로 OLED에 나타내 보겠습니다.

![image](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b040465e-bfae-4f6c-b6bf-d364f305c8c0)

OLED LCD size가 128×32이므로 아이콘은 32×32로 준비합니다.   
각각의 파일로 저장해 둡니다.

![화면 캡처 2024-05-29 143553](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/d4972d47-d0c7-4a32-a0ae-c5f6edb56883)

[이미지에 대한 출처 Link](https://www.flaticon.com/kr/packs/cute-emoticon-expression?word=%ED%91%9C%EC%A0%95)

저는 아래 화면에서 변환 해주었습니다.   
[이미지 변환 사이트](https://javl.github.io/image2cpp/)

![화면 캡처 2024-05-29 144440](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/8b22059a-a7d7-4f1c-a395-b53b0b8b2767)

![화면 캡처 2024-05-29 144807](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/41e081cf-8b69-40a9-860d-4f37e5c2ac8b)

사진을 넣고 Generate code 를 클릭 후 코드를 입력하여 줍니다.

<img width="1017" alt="스크린샷 2024-05-30 오전 12 52 12" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f70f94a3-5634-4f28-ba64-61f1a947707f">

Arduino에 들어가서 오른쪽 표시된 곳을 클릭 후 새파일을 만든 뒤.  
 images.h로 파일을 이어준 뒤 코드를 넣어줍니다,

<img width="1331" alt="스크린샷 2024-05-30 오전 12 56 25" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/3dca43e8-e481-4853-9a40-d7637a6469b5">

<img width="715" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/d2ced017-e310-40af-9c7b-f755e3f4b245">

<img width="1624" alt="스크린샷 2024-05-29 오후 4 28 05" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6cd0836b-b536-4599-bb08-75a64bfbcf61">

아래는 코드입니다.   

<img width="566" alt="스크린샷 2024-05-30 오전 1 01 39" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/91a1b042-c885-48b3-9cd6-e7bab31860cc">.  

<img width="455" alt="스크린샷 2024-05-30 오전 1 02 06" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aef0b679-9868-41ca-b6af-419221e227ff">

코드를 업로드하고 Display를 확인하시면 결과값을 확인할 수 있습니다. 

<img width="587" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/f41e538b-f191-4198-8322-2cd871073229">


## OLED display에 미세먼지 상태 표시

먼저 코드입니다.

<img width="797" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/100f0057-4641-4473-90da-120ff16e2671">
<img width="508" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a0a00656-350d-4239-9852-18145fa82e3c">
<img width="570" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b9d8a39e-7465-4382-b81f-1f06e66e1e31">
<img width="610" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/61b1f534-fb6c-4091-a029-7bb09c614510">
<img width="464" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/6c80308f-d4b3-4baa-9bdb-1a17d5040063">

코드를 업로드하고 Display를 확인하시면 결과값을 확인할 수 있습니다.

<img width="613" alt="image" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/c3d27058-ee9f-4963-a4d3-f273b26be9f8">

## 리뷰
과거에 날씨 어플리케이션을 잠깐 만들어본적이 었었는데 그때의 기억이 되살아나서 재밌었고    
그 당시에는 외국의 사이트를 활용하여 만들었지만 이렇게 우리나라 공공데이터를 활용하여 만들수 있다는 점을 알아가고.  
우리나라의 데이터를 활용해서도 날씨 어플리케이션을 만들어볼까 생각이 들었다. 

