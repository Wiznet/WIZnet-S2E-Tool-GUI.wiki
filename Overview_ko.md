----
**Overview contents**
- [Environment](#environment)
- [Support Devices](#support-devices)
- [Layout](#layout)
----

**WIZnet-S2E-Tool-GUI** 는 WIZnet Serial to Ethernet 제품을 위한 설정 프로그램입니다.

>지원 디바이스는 [Support Devices](#support-devices)를 참조하세요.

플랫폼에 독립적인 Python 기반으로 동작하며, 3.6 이상 버전 사용을 권장합니다.

![](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png?raw=true)

----

## Environment

### Windows 

- Windows 7
- Windows 10

  해상도 **1440*900 이상**에서 사용하는 것을 권장합니다.

  Windowns용 실행 파일(.exe)은 [Github repository의 Release page](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)에서 받으실 수 있습니다.


### Linux
- Ubuntu \

  Ubuntu 환경에서는 python 명령을 통해 실행합니다. 

  Command 기반으로 동작하는 [CLI configuration tool](https://github.com/Wiznet/WIZnet-S2E-Tool)을 사용해도 됩니다.

----

## Support Devices

### 1 Port Serial to Ethernet Module
- [WIZ750SR](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr:start)
  - [WIZ750SR Github page](https://github.com/Wiznet/WIZ750SR)
- [WIZ750SR-100](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr-100:start)
- [WIZ750SR-105](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr-105:start)
- [WIZ750SR-110](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr-110:start)
- [WIZ107SR](http://www.wiznet.io/product-item/wiz107sr/) & [WIZ108SR](http://www.wiznet.io/product-item/wiz108sr/)

### 2 Port Serial to Ethernet Module
- [WIZ752SR-120](https://wizwiki.net/wiki/doku.php?id=products:s2e_module:wiz752sr-120:start)
- [WIZ752SR-125](https://wizwiki.net/wiki/doku.php?id=products:s2e_module:wiz752sr-125:start)

----

## Layout

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/gui_layout.png" width="100%"></img>


설정 프로그램은 위 그림과 같이 기능 별로 구분됩니다.

### ① 상단 Icon Menu
제품의 검색, 설정 저장, 펌웨어 업로드, 리셋 등을 담당
### ② Network Interface configuration
여러 종류의 네트워크 어댑터를 사용하는 경우, 사용할 대역 선택
### ③ 검색된 Device List
네트워크 상에서 검색된 제품 리스트 표시
### ④ Search method
제품 검색 방법 설정
Default: UDP broadcast
### ⑤ Status bar
Configuration Tool의 동작 상태 표시
### ⑥ General options
제품 상세 설정 확인 및 변경
Basic settings / Options / User I/O의 세 개 탭으로 구성 (WIZ750SR 기준)
### ⑦ Each channel options
채널 별 옵션 설정

----