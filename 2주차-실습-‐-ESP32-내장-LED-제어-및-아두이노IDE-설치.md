* 목차
  * 아두이노
    * 아두이노 IDE 설치
    * 아두이노 error 해결
  * ESP32-내장LED 실습
# 아두이노 IDE 설치
1. 먼저 아두이노 사이트에 들어가 설치를 진행해 줍니다. <p>Link: https://www.arduino.cc/ </p>   
> 제가 표시 해둔 SOFTWARE에 클릭하여 들어가 줍니다.   

<p><img width="960" alt="화면 캡처 2024-03-16 002323" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/b29444eb-7614-41ba-831d-00cf0a176403">   </P>

   <p>2. 저는 현재 window를 사용하고 있기에 window용을 다운로드 해줍니다. </p>
 
<p><img width="960" alt="화면kj 캡처 2024-03-16 002343" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/7798471c-3125-452c-8ba5-993c3f70f159"></P>

3. 다음으로 아래 링크를 클릭하여 cp210 드라이브를 설치해줍니다. <p>Link: https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads </p>    
> 이것 또한 윈도우 버전으로 설치 하였습니다.

<img width="960" alt="스딜124235" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/5d811b48-b798-4ada-b386-1133a5fb1794">

4. 아두이노IDE를 실행 후 왼쪽 상단에 file -> Preferences에 들어가 준 후  표시해둔 URL에 
<p> "https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json"</p>
<p>입력해 줍니다</p>
<img width="846" alt="스디3 2024-03-15 222104" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a9ea2be1-f35f-495b-a7ce-7aa7d5b63781">

5. 다음으로 제가 표시해둔 곳을 클릭하여 esp32boards를 설치해 줍니다.


<img width="846" alt="스디4 2024-03-15 222145" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/730cd4e7-5655-4927-8da4-407a857205de">

6. 설치후 Select Board를 클릭 하여 port를 설정해 줍니다


<img width="308" alt="화면 khj캡처 2024-03-16 004345" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/a183ac67-e466-405d-a392-03f128c88e8e">

7. DOIT ESP32 DEVKIT V1을 클릭 해 준후 저는 COM3에 연결이 되어있기에 클릭해 줍니다
<img width="846" alt="스디40123 2024-03-15 223400" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/aeefbfe2-5467-47a6-94ab-4f01d1c2d463">

8. 코드를 작성해 줍니다. 
> file -> example -> 01.Basic -> Blink 로 들어가 줍니다
> > Blink 를 눌러주신다면 코드가 자동으로 작성이 될것입니다.
<img width="326" alt="화면 캡처 2024-03-16 231128" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/2df72789-41ea-4c0e-805c-0300704dae3a">

9. 마지막으로 upload를 눌러서 코드를 실행해 줍니다.
<img width="416" alt="화면 캡처 2024-03-16 231429" src="https://github.com/wogns-kim/Jaehoon_SmartDevicePractice/assets/84609921/052956d8-a0ac-4f43-9413-db37d7cfed1a">




