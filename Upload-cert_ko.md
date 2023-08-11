

**이 가이드는 SSL을 지원하는 장치를 위한 문서입니다.**

지원 장치는 다음과 같습니다.

- WIZ5xxSR-RP Series
  - [WIZ500SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ500SR-RP/overview)
  - [WIZ505SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ505SR-RP/overview)
  - [WIZ510SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ510SR-RP/overview)



## 인증서 업로드 가이드

**WIZ5XXSR-RP 시리즈**는 SSL을 지원하며, 이에 따라 인증서를 사용하기 위한 옵션을 지원합니다.

인증서 업로드는 Setting과 별도로 동작하며, `Certificate manager` 탭을 통해 인증서를 업로드 할 수 있습니다.

>다른 장치에서는 `Certificate manager` 탭이 표시되지 않습니다.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/tab-certificate-manager.png" width="80%"></img>

인증서 파일은 아래 세 유형으로 구분됩니다.

* Root CA
* Client certificate
* Private key

업로드 과정은 다음과 같습니다.

1. Load file 버튼을 클릭 후 알맞은 파일을 선택합니다. 확장자는 crt, pem, key가 기본 값이며 다른 확장자를 사용하는 경우 All files를 선택합니다.

2. Save to device 버튼을 클릭하여 인증서를 저장합니다.

3. Upload complete 성공 팝업을 확인합니다.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/certificate-save-success.png" width="40%"></img>

에러 메시지가 발생하는 경우는 디바이스로부터 응답을 받지 못한 경우입니다.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/certificate-save-fail.png" width="40%"></img>


* 인증서 파일을 제대로 불러오지 못했거나, 인증서 내용이 올바르지 않은 경우 발생할 수 있습니다.
* 디바이스가 준비되지 않은 상태에서 업로드 한 경우

이 경우 Save to device 버튼을 다시 클릭하여 업로드를 재시도 할 수 있습니다. 

문제가 계속 발생할 경우, 채널톡 또는 포럼으로 문의해 주세요.


