
**Common Configuration contents**
- [Search](#search)
- [Setting](#setting)
- [Firmware Upload](#firmware-upload)
  - [FW from Git](#fw-from-git)
- [Reset](#reset)
- [Factory Reset](#factory-reset)
- [장치별 참고 사항](#장치별-참고-사항)


## Search

Config Tool을 실행하고 `Search` 버튼을 클릭합니다.

디바이스가 켜져 있고 동일한 네트워크에 연결되어 있다면 검색된 장치의 MAC 주소와 장치 이름을 확인할 수 있습니다.

장치를 클릭하면 우측 창의 각 컴포넌트에 현재 장치의 설정 정보가 나타납니다.


<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/wizconfig_main_V1.0.0.png" width="100%"></img>

### Device Search

검색은 기존과 같이 툴바의 `Device Search` 버튼으로 실행할 수 있습니다.
동일한 기능이 `File > Device Search` 메뉴에도 추가되었고, 단축키 `F5`로도 바로 실행할 수 있습니다.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/file-menu-device-search.png" width="280"></img>

툴바로 마우스를 다시 이동하지 않고 빠르게 새 검색을 실행하고 싶을 때 유용합니다.

### Search Method - WIZ1x0SR (UDP:1460)

`Search method` 영역에 `WIZ1x0SR (UDP:1460)` 옵션이 추가되었습니다.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/search-method-wiz1x0sr.png" width="280"></img>

이 옵션을 선택하면 UDP 1460 기반의 WIZ1x0SR 검색이 함께 수행됩니다.
추가 검색 경로가 활성화되므로 전체 검색 시간은 더 길어질 수 있습니다.

먼저 이 옵션을 선택한 뒤 `Device Search`를 실행해야 합니다.

### WIZ1x0SR 장비 검색

`WIZ1x0SR (UDP:1460)`를 선택하고 `Device Search`를 실행하면 다음 장비를 WIZ1x0SR 검색 방식으로 찾을 수 있습니다.

- WIZ100SR
- WIZ105SR
- WIZ110SR
- WIZ1000

이 장비들은 검색 결과 목록에서 모두 `WIZ1x0SR`로 표시됩니다.

검색된 장비를 선택하면 우측 설정 영역에 이전 버전과 같은 형태의 WIZ1x0SR 설정 UI가 표시됩니다.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/wiz1x0sr-config-ui.png" width="100%"></img>

### 반복 검색 (Retry Search)

검색은 기본적으로 최대 3회 자동 반복되며, 매 회 결과를 누적하여 누락 장비를 최소화합니다.
예상 장비 수에 도달하면 조기 종료됩니다.

- 설정 위치: Search options > **Set search retry count**

### 고급 검색 옵션 (Advanced Search Options)

Search options > **Advanced Search Options** 메뉴에서 검색 동작을 세부적으로 조정할 수 있습니다.

#### 검색 옵션 (Search Options)

| 설정 | 기본값 | 설명 |
|------|--------|------|
| Expected Device Count | 0 | `0`으로 설정하면 항상 최대 반복 횟수만큼 검색을 수행합니다. N으로 설정하면 N개 이상 발견 시 조기 종료 — 네트워크의 정확한 장비 수를 알고 있을 때 불필요한 반복을 줄이는 데 유용합니다 |
| Max Retry Count | 3 | 검색 반복 횟수. 각 회차의 결과가 누적 병합됩니다 |

#### 브로드캐스트 타이밍 (Phase 1)

| 설정 | 기본값 | 설명 |
|------|--------|------|
| Broadcast Timeout | 3.0초 | 1회 검색당 UDP 브로드캐스트 응답 최대 대기 시간. 이 시간 안에 응답이 없으면 해당 회차 종료 후 다음 반복 시작 (권장: 일반 3.0초 / 빠른 네트워크 2.0초 / 느린 네트워크 5.0초) |
| Loop Select Timeout | 0.5초 | 가장 최근 응답 수신 이후 추가 대기 시간. 이 시간 안에 새 응답이 오면 타이머를 리셋하고 계속 대기합니다. 구형/응답 느린 장비 환경에서는 늘릴 것 |
| Signal Stabilization Delay | 50ms | 결과 emit 전 PyQt signal queue 안정화 대기 시간 (0~1000ms) |
| Skip Signal Delay *(실험적)* | 꺼짐 | 안정화 딜레이 생략 — 약 50ms 단축되지만 signal queue 불안정 가능성 있음 |

**타이밍 계산**

Phase 3(장비 정보 조회)는 **모든 retry 라운드가 완료된 후 1회만** 실행됩니다(각 라운드 후 실행 아님).
연속 라운드 사이에는 **100ms 인터라운드 딜레이**가 있습니다.

- **장비 응답 없는 경우** — 각 회차가 Broadcast Timeout 전체를 대기합니다:
  ```
  총 소요 시간 ≈ Max Retry Count × Broadcast Timeout + (Max Retry Count − 1) × 100ms 인터라운드 딜레이
  ```
  *예(3회 반복, 3.0초 타임아웃): 3 × 3.0 + 2 × 0.1 = **9.2초** (Phase 1만, Phase 3 없음)*

- **장비 응답이 있는 경우** — 각 회차는 마지막 응답 직후 종료됩니다:
  ```
  회차당 소요 ≈ (해당 회차 마지막 응답 시각) + Loop Select Timeout
  Phase 1 합계 ≈ Σ(각 회차 소요) + (회차 수 − 1) × 100ms 인터라운드 딜레이
  Phase 3 ≈ 가장 느린 장비 1개의 응답 시간  (전체 장비 병렬 조회)
  총 소요 ≈ Phase 1 합계 + Phase 3
  ```
  *예(3회 반복, 회차별 마지막 응답 0.8초, Loop Select 0.5초, 장비 10개, 최대 응답 1.0초):*
  *Phase 1 = 3 × (0.8 + 0.5) + 2 × 0.1 = **4.1초**, Phase 3 ≈ **1.0초** → 총 ≈ **5.1초***

#### 장비 정보 조회 타이밍 (Phase 3)

| 설정 | 기본값 | 설명 |
|------|--------|------|
| Device Query Timeout | 1.5초 | 개별 장비 정보 조회 타임아웃. 발견된 모든 장비를 **병렬로** 조회하므로 Phase 3 총 소요 시간 ≈ 가장 느린 장비 1개의 응답 시간(합산 아님). 응답 느린 장비 환경에서는 늘릴 것 (권장: 일반 1.5초 / 느린 장비 2.0초 / 고속 1.0초) |

> **On-demand Query** (디버그 섹션): 활성화 시 검색 중 Phase 3를 완전히 건너뜁니다. 장비 정보는 사용자가 해당 장비를 클릭할 때 조회됩니다. 아래 설명 참고.

#### UI 설정

| 설정 | 기본값 | 설명 |
|------|--------|------|
| Progress Bar Update Step | 10% | 진행바 갱신 주기. 값이 작을수록 부드럽지만 CPU 사용량 증가 |
| Progress Bar Auto-hide Delay | 1000ms | 검색 완료 후 진행바가 유지되는 시간 |

#### 디버그 / 실험적 기능

| 설정 | 기본값 | 설명 |
|------|--------|------|
| Show Elapsed Time | 꺼짐 | 검색 완료 후 상태바에 총 소요 시간 표시 (디버그용) |
| On-demand Query *(실험적)* | 꺼짐 | **꺼짐(기본)**: 검색 후 모든 장비의 상세 정보를 자동 조회 — 클릭 즉시 정보 확인 가능. **켜짐**: 검색 중 Phase 3 생략으로 검색 완료가 빨라지지만, 장비를 처음 클릭할 때 해당 장비 정보를 실시간 조회하여 약 1~2초 대기 발생. 검색 속도와 첫 클릭 응답성 간의 트레이드오프 |

## Setting

'Setting' 버튼을 눌러 디바이스를 설정할 수 있습니다.

우측 컴포넌트에서 설정을 변경하고 버튼을 눌러 적용합니다.


* Setting success

  설정이 정상적으로 수행되면 다음과 같은 팝업 창이 나타납니다.

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_setok.png" width="40%"></img>

* Setting warning

  * 장치로부터 설정에 대한 응답을 받았지만 확인이 필요한 경우입니다.
  * 설정이 적용되지 않았을 수도 있습니다.

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_set_warning.png" width="45%"></img>

  이 경우, 다음을 확인합니다.

  * 디바이스 펌웨어 버전 
    * 장치의 펌웨어가 최신 버전이 아닌 경우 호환성 문제가 발생할 수 있습니다.
    * 펌웨어를 최신 버전으로 업데이트 후 사용을 권장합니다.

* Setting fail

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_set_failed.png" width="30%"></img>

  * 설정 후 디바이스로부터 응답이 없는 경우입니다.
  * 디바이스가 연결된 상태인지 확인해 보세요.


* Invalid parameter

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_invalid.png" width="30%"></img>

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
  
  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_upload_ok.png" width="35%"></img>

>펌웨어 업로드 시 TCP 50002번 포트를 사용합니다. 방화벽 또는 백신 프로그램에 의해 해당 포트가 막히는 경우 업로드가 정상적으로 수행되지 않을 수 있습니다.
>이 경우 방화벽 또는 백신 프로그램의 사용을 잠시 중지하고 다시 시도합니다.

자세한 내용은 아래 링크를 참조하세요.

  * [FAQ: Firmware를 업로드 할 수 없습니다](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/FAQ_ko#firmware%EB%A5%BC-%EC%97%85%EB%A1%9C%EB%93%9C-%ED%95%A0-%EC%88%98-%EC%97%86%EC%8A%B5%EB%8B%88%EB%8B%A4)

올바르지 않은 펌웨어를 사용할 경우 제품의 동작이 보장되지 않습니다.

**펌웨어 업로드 중에는 전원을 끄지 마십시오. 오동작의 원인이 될 수 있습니다.**

### FW from Git

툴바의 `Upload` 버튼은 이제 드롭다운 메뉴를 포함하며 두 가지 옵션을 제공합니다:

- **FW from local PC** — 파일 선택 대화상자 열기 (기존 방식)
- **FW from Git** — WIZnet 공식 GitHub 저장소에서 직접 펌웨어를 다운로드

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/firmware_upload_dropdown.png" width="35%"></img>

**사용 방법:**

1. 장치 목록에서 장치를 선택합니다.
2. `Upload` 버튼의 드롭다운 화살표를 클릭하고 **FW from Git**을 선택합니다.
3. FW from Git 다이얼로그가 열리며, 선택된 장치에 사용 가능한 펌웨어 릴리즈 목록이 표시됩니다.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/firmware_upload_fw_from_git.png" width="35%"></img>

4. 원하는 펌웨어 버전을 선택하고 **Download & Load**를 클릭합니다.
5. 펌웨어 파일이 자동으로 다운로드되고 업로드 필드에 로드됩니다.
6. 이후 일반 펌웨어 업로드 절차를 진행합니다.

> **참고 사항:**
> - 인터넷 연결이 필요합니다.
> - 다운로드 경로는 `Options > FW 다운로드 경로...`에서 변경할 수 있습니다.
> - 펌웨어 업로드에는 **App(애플리케이션) 바이너리**만 사용합니다. Boot 펌웨어는 지원되지 않습니다.

## Reset

* 디바이스를 재시작(Reboot) 합니다.


## Factory Reset

* 설정을 공장 초기 설정 값(Factory default)로 되돌립니다.
* 디바이스 초기화가 완료되면 자동으로 재시작 됩니다.

'Factory' 버튼을 누르면 진행 확인 팝업 창이 나타나며, 확인 버튼을 누르면 공장 초기화가 진행됩니다.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_factory.png" width="45%"></img>

## 장치별 참고 사항

### WIZ107SR / WIZ108SR

WIZ107SR 및 WIZ108SR은 다른 지원 장치와 다음과 같은 차이점이 있습니다:

| 항목 | WIZ107SR / WIZ108SR | 기타 장치 |
|------|---------------------|-----------|
| 최대 보드레이트 | 230400 bps | 최대 3 Mbps (장치별 상이) |
| TCP 재전송 타임아웃 (TR) | 미지원 — UI에서 숨김 | 대부분 지원 |
| 9-bit 데이터 비트 | 사용 불가 | 일부 장치 지원 |
| PPPoE | 지원 (탭 표시) | 장치별 상이 |
| DDNS | 지원 (탭 표시) | 장치별 상이 |
| 시리얼 인터페이스 | RS232 / RS422 / RS485 | RS232 (대부분) |
