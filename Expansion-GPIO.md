
----
**Expansion GPIO contents**
- [Expansion GPIO](#expansion-gpio)
  - [Refresh time](#refresh-time)
  - [Expansion GPIO](#expansion-gpio-1)
  - [Support devices](#support-devices)
- [Reference](#reference)

----

# Expansion GPIO

WIZ750SR Series 디바이스는 확장 GPIO(User I/O)를 지원하고 있습니다.

기본적으로 User I/O 탭은 숨겨져 있으며, 디바이스 search 후 클릭하면 우측 상단 설정 창에 **User I/O** 라는 이름의 탭이 나타납니다.

>장치를 클릭해도 User I/O 탭이 나타나지 않는다면 기능을 지원하지 않는 장치이거나 Tool에서 지원하지 않는 장치일 것입니다. 이 경우 아래 링크에 문의 바랍니다.
>- [Github Issue page](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/issues)
>- [WIZnet Forum](https://forum.wiznet.io/)

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/expanison-gpio-tab.png" width="100%"></img>

이제 User I/O 탭으로 진입하여 확장 GPIO에 대한 모니터링 또는 설정을 할 수 있습니다.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/expansion-gpio.png" width="100%"></img>


## Refresh time

Refresh time 옵션을 사용해 업데이트 주기를 설정합니다. 기본값은 **10 sec** 입니다.

>GPIO Value는 User I/O 탭을 열고 있는 동안에만 업데이트 됩니다.

**Options**
* **None**: GPIO value를 업데이트 하지 않음
* **1, 5, 10, 30 sec**: 설정 주기마다 GPIO value 업데이트


## Expansion GPIO

Expansion GPIO에서 4개 GPIO(GPIO A~D)에 대한 값을 확인하거나 설정(Digital output only) 할 수 있습니다.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/expansion-gpio-options.png" width="100%"></img>

* Digital Input: Read only
* Digital Output: R/W
* Analog Output: Read only


## Support devices

* WIZ750SR series
  * [WIZ750SR Datasheet Part](http://wizwiki.net/wiki/doku.php/products:wiz750sr:datasheet:start#x2_supervisor_jumper_1x6_expansion_gpio_app_boot)
* W7500(P)-S2E


# Reference

* [WIZ750SR Command Manual: User I/O Settings](http://wizwiki.net/wiki/doku.php/products:wiz750sr:commandmanual:en#user_i_o_settings)
