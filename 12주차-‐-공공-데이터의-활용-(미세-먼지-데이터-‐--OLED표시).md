* 목차
  * ESP32실습
     * 미세 먼지 데이터를 받아 OLED 표시
     * 빛 감지 센서값 읽기
     * 빛 센서값 데이터 로깅
     * Firebase의 데이터 활용  
     * Firebase 웹 앱 호스팅

# ESP32실습
## ⭐️ 미세 먼지 데이터를 받아 OLED 표시

먼저 공공데이터포털에 접속하여 가입 및 로그인 합니다.

![화면 캡처 2024-05-29 140659](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b174ac0d-f6af-4d15-a568-bae9e869b24b)

“한국환경공단_에어코리아_대기오염정보”라는 Open API 데이터를 활용해 보겠습니다.

![화면 캡처 2024-05-29 141156](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/bf4a19c3-b336-4cca-bfd2-88e64fe70131)

활용신청 버튼을 클릭 후 스크롤을 내려 활용 목적을 입력합니다.   
저는 연구를 선택 후 ESP32 개발 로 적어주었습니다.

![화면 캡처 2024-05-29 141329](https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/0bfd28a4-0929-4379-8844-14ebae24f572)


