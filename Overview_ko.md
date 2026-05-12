
**Overview contents**
- [Support Devices](#support-devices)



**WIZnet-S2E-Tool-GUI** 는 WIZnet Serial to Ethernet 제품을 위한 설정 프로그램으로, 네트워크 상에서 제품의 검색, 설정 변경, 펌웨어 업로드 등을 지원합니다.

플랫폼에 독립적인 Python 기반으로 동작하며, 3.6 이상 버전 사용을 권장합니다.

>지원 디바이스는 [Support Devices](#support-devices)를 참조하세요.

![](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png?raw=true)



## 사용 환경

### Windows
- Windows 7
- Windows 10
- Windows 11

  **1440*900 또는 그 이상의 환경에서 사용하는 것을 권장합니다.** 

  실행 파일은 [릴리즈 페이지](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)에서 다운로드 할 수 있습니다.


### Linux
- Ubuntu

WIZnet-S2E-Tool-GUI은 **python 3.6** 이상 버전에서 동작합니다.

아래 커맨드로 버전을 확인할 수 있습니다.

```
$ python --version
```

Github repository를 clone 하여 Configuration Tool을 실행합니다.

```
$ git clone https://github.com/Wiznet/WIZnet-S2E-Tool-GUI
$ cd WIZnet-S2E-Tool-GUI
$ sudo pip install -r requirements.txt
```

```
$ python main_gui.py
```

[CLI configuration tool](https://github.com/Wiznet/WIZnet-S2E-Tool)도 사용 가능합니다.


## Support Devices

WIZnet-S2E-Tool-GUI에서 지원하는 제품 리스트는 다음과 같습니다.

### 1 Port Serial to Ethernet Module

- [WIZ750SR](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR)
  - [WIZ750SR Github repository](https://github.com/Wiznet/WIZ750SR)
- [WIZ750SR-100](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR-1xx-Series/WIZ750SR-100)
- [WIZ750SR-105](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR-1xx-Series/WIZ750SR-105)
- [WIZ750SR-110](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR-1xx-Series/WIZ750SR-110)
- [WIZ107SR](https://docs.wiznet.io/Product/S2E-Module/WIZ107SR) & [WIZ108SR](https://docs.wiznet.io/Product/S2E-Module/WIZ108SR)
- WIZ1x0SR Series
  - WIZ100SR
  - WIZ105SR
  - WIZ110SR
  - WIZ1000
  > **Note:** 해당 모델들은 장비에서 모델명을 제공하지 않으므로 검색 결과에서 모두 `WIZ1x0SR`로 표시됩니다.
- WIZ5xxSR-RP Series
  - [WIZ500SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ500SR-RP/overview)
  - [WIZ505SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ505SR-RP/overview)
  - [WIZ510SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ510SR-RP/overview)
- W55RP20-S2E
- W55RP20-S2E-2CH
- W232N
- IP20


### 2 Port Serial to Ethernet Module

- [WIZ752SR-120](https://docs.wiznet.io/Product/S2E-Module/WIZ752SR-12x-Series/WIZ752SR-120)
- [WIZ752SR-125](https://docs.wiznet.io/Product/S2E-Module/WIZ752SR-12x-Series/WIZ752SR-125)

### Pre-programmed MCU
- [W7500(P)-S2E](https://docs.wiznet.io/Product/Pre-programmed-MCU/W7500P-S2E/w7500p-s2e-EN)
