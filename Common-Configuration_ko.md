
**Common Configuration contents**
- [Search](#search)
- [Setting](#setting)
- [Firmware Upload](#firmware-upload)
- [Reset](#reset)
- [Factory Reset](#factory-reset)


## Search

Config Tool을 실행하고 `Search` 버튼을 클릭합니다.

디바이스가 켜져 있고 동일한 네트워크에 연결되어 있다면 검색된 장치의 MAC 주소와 장치 이름을 확인할 수 있습니다.

장치를 클릭하면 우측 창의 각 컴포넌트에 현재 장치의 설정 정보가 나타납니다.


<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main_V1.0.0.png" width="100%"></img>

## Setting

'Setting' 버튼을 눌러 디바이스를 설정할 수 있습니다.

우측 컴포넌트에서 설정을 변경하고 버튼을 눌러 적용합니다.


* Setting success

  설정이 정상적으로 수행되면 다음과 같은 팝업 창이 나타납니다.

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_setok.png" width="40%"></img>

* Setting warning

  * 장치로부터 설정에 대한 응답을 받았지만 확인이 필요한 경우입니다.
  * 설정이 적용되지 않았을 수도 있습니다.

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_set_warning.png" width="45%"></img>

  이 경우, 다음을 확인합니다.

  * 디바이스 펌웨어 버전 
    * 장치의 펌웨어가 최신 버전이 아닌 경우 호환성 문제가 발생할 수 있습니다.
    * 펌웨어를 최신 버전으로 업데이트 후 사용을 권장합니다.

* Setting fail

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_set_failed.png" width="30%"></img>

  * 설정 후 디바이스로부터 응답이 없는 경우입니다.
  * 디바이스가 연결된 상태인지 확인해 보세요.


* Invalid parameter

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_invalid.png" width="30%"></img>

  * 설정 값이 잘못 입력되었거나 범위에 맞지 않는 경우입니다.
  * 팝업 창에서 해당되는 설정을 확인하고 수정 후 다시 시도합니다. 

## Firmware Upload

`Upload` 버튼을 사용하여 디바이스 펌웨어를 업로드 할 수 있습니다.

**Configuration Tool을 통해 펌웨어를 업로드 할 경우 App 영역 binary만 사용해야 합니다.**

>펌웨어 파일은 [WIZnet github](https://github.com/Wiznet) 내 각 제품 repository 또는 [Document site](https://docs.wiznet.io/Product/S2E-Module/s2e_module)에서 찾으실 수 있습니다.

WIZ750SR series 디바이스의 경우는 아래 링크를 참조하세요.

**Get WIZ750SR Firmware**

* [Official release version](https://github.com/Wiznet/WIZ750SR/releases)

펌웨어 업로드 완료 시 아래 팝업을 확인할 수 있습니다.
  
  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_upload_ok.png" width="35%"></img>

>펌웨어 업로드 시 TCP 50002번 포트를 사용합니다. 방화벽 또는 백신 프로그램에 의해 해당 포트가 막히는 경우 업로드가 정상적으로 수행되지 않을 수 있습니다.
>이 경우 방화벽 또는 백신 프로그램의 사용을 잠시 중지하고 다시 시도합니다.

자세한 내용은 아래 링크를 참조하세요.

  * [FAQ: Firmware를 업로드 할 수 없습니다](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/FAQ_ko#firmware%EB%A5%BC-%EC%97%85%EB%A1%9C%EB%93%9C-%ED%95%A0-%EC%88%98-%EC%97%86%EC%8A%B5%EB%8B%88%EB%8B%A4)

올바르지 않은 펌웨어를 사용할 경우 제품의 동작이 보장되지 않습니다.

**펌웨어 업로드 중에는 전원을 끄지 마십시오. 오동작의 원인이 될 수 있습니다.**


## Reset

* 디바이스를 재시작(Reboot) 합니다.


## Factory Reset

* 설정을 공장 초기 설정 값(Factory default)로 되돌립니다.
* 디바이스 초기화가 완료되면 자동으로 재시작 됩니다.

'Factory' 버튼을 누르면 진행 확인 팝업 창이 나타나며, 확인 버튼을 누르면 공장 초기화가 진행됩니다.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_factory.png" width="45%"></img>
