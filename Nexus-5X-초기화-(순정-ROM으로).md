## 순정 ROM 다운로드

1. [Google Developer Nexus Factory](https://developers.google.com/android/nexus/images?hl=ko-KR)
에 접속해서 Nexus 5X에 맞는 bullhead ROM 다운로드

2. 압축을 푼 다음 cmd를 켜서 압축 푼 폴더로 이동

---

    $ adb reboot bootloader
    $ fastboot devices // fastboot가 모바일 기기를 인식하는지 확인
    $ flash-all.bat

> 위와 같이 입력하면 자동으로 순정 ROM 초기화가 됨

*자동으로 재부팅이 되지 않을 경우에는 recovery 모드로 부팅하여 공장 초기화를 진행하면 정상적으로 작동됨*