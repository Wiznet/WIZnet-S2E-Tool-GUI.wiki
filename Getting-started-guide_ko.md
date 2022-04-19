

**Getting started guide contents**
- [Configuration tool 설치 및 실행](#configuration-tool-설치-및-실행)
  - [Using excutable file (.exe)](#using-excutable-file-exe)
  - [Using Python (Windows)](#using-python-windows)
  - [Using Python (Linux)](#using-python-linux)


## Configuration tool 설치 및 실행

### Using excutable file (.exe)

[Release page](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)에서 윈도우 용 실행 파일(.exe)을 다운로드 할 수 있습니다.

파일을 다운로드 후 실행합니다.

Tool이 정상적으로 실행되면 다음과 같은 화면을 볼 수 있습니다. 

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png" width="85%"></img>


프로그램 실행이 되지 않을 경우, 아래 링크를 참조하세요.

* [Troubleshooting Guide: Configuration tool을 실행할 수 없습니다.](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/FAQ_ko#configuration-tool%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%A0-%EC%88%98-%EC%97%86%EC%8A%B5%EB%8B%88%EB%8B%A4)


### Using Python (Windows)

실행 파일 사용에 문제가 있거나 Linux 및 Mac OS와 같은 Windows 외 OS를 사용하는 경우,
Python을 사용하여 직접 Configuration Tool을 실행할 수 있습니다.


#### 1) Python 3 설치

Configuration Tool은 Python 3.6 버전 이상에서 동작합니다.

>Python이 설치되어 있지 않다면, [Python download page](https://www.python.org/downloads/)에서 실행 파일을 받아 설치해 주세요.

>Python을 설치할 때 **check 'Add Python 3.X to PATH'** 옵션을 체크해야 합니다.
><img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/install_python.png" width="60%"></img>
<Python3 install on windows>


#### 2) Configuration tool 다운로드

[WIZnet-S2E-Tool-GUI GitHub page](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI)에서 전체 소스코드를 다운로드 합니다.

zip 파일로 다운로드 하거나, git을 사용합니다.

```
git clone https://github.com/Wiznet/WIZnet-S2E-Tool-GUI
```


#### 3) 필수 패키지 설치

Windows의 커맨드 프롬프트를 실행 후 아래 명령어를 입력하여 Tool 실행에 필요한 패키지를 설치합니다.

>이 때 configuration tool의 경로로 미리 이동 후 주소 입력 창에 `cmd`를 입력하면 현재 경로에서 command prompt를 실행할 수 있습니다.

><img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/open_cmd.png" width="75%"></img>

```
pip install -r requirements.txt
```

#### 4) Tool 실행

이제 아래 커맨드를 사용하여 Tool을 실행합니다.

```
python main_gui.py
```


<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/python_excute_gui.png" width="75%"></img>



### Using Python (Linux)

#### 1) Python 버전 확인


Configuration Tool은 Python 버전 3.6 이상에서 동작합니다.

Ubuntu Desktop 14.04 이상을 사용하는 경우 python3이 기본적으로 설치되어 있지만, `python` 명령어에 연결된 버전은 `python2`일 수 있습니다.

아래 명령으로 현재 Python 버전을 확인할 수 있습니다.

`$ python --version`

현재 버전이 python2 인 경우 **연결된 버전을 변경**하거나 `python` 대신 `python3` 명령을 사용할 수 있습니다.

`$ python3 --version`


#### 2) 패키지 설치

Configuration Tool 사용에 필요한 패키지를 설치합니다.

```
pip install -r requirements.txt
```

현재 연결된 버전이 python2 라면 `pip3`을 사용합니다.

```
pip3 install -r requirements.txt
```

#### 3) 실행

Python을 사용하여 프로그램을 실행합니다.

```
python main_gui.py
```

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_linux_2.png" width="70%"></img>
