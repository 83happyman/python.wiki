# 준비작업 #
'''
ctrl + alt + t             - 터미널 열기 \n
$ sudo apt-get update        - 업데이트 목록 갱신 \n
$ sudo apt-get upgrade       - 현재 패키지 업그레이드 \n
$ sudo apt-get dist-upgrade  - 신규 업데이트 설치 \n
$ sudo apt install curl      - 'curl' 패키지 설치 \n
'''

## Docker Install ##
'''
$ curl -fsSL https://get.docker.com/ | sudo sh

## sudo 없이 사용하기 ##
# docker는 기본적으로 root권한이 필요합니다.
# root가 아닌 사용자가 sudo없이 사용하려면 해당 사용자를 docker그룹에 추가합니다.

$ sudo usermod -aG docker $USER        - 현재 접속중인 사용자에게 권한주기
$ sudo usermod -aG docker your-user    - your-user 사용자에게 권한주기

'''


## 가상머신에 설치하기 ##
'''
# 설치확인하기 ##
설치가 완료되었다면 정상적으로 설치되었는지 도커 명령어를 입력해 확인해 봅니다.

$ docker version

'''

===================================================


## 리눅스 추가 설정 ##

### 리눅스용 Editor ###
'''
vi는 리눅스를 포함하여 거의 모든 유닉스 시스템에서 사용되는 편집기 프로그램입니다.
현재는 vi의 성능을 개선시킨 vim이 많이 사용되고 있으며,
우분투에서도 vi 명령어를 실행할 경우 vim이 실행되게 됩니다.

# 설치 및 실행 #
$ sudo apt-get install vim
$ vim
                        ":o [파일명.확장자]" - 시작시 파일이름 정하기
                        ":w [파일명.확장자]" - 저장하기
                        ":wq" / ":q" / ":q!" - 저장후종료/종료/저장없이 종료

'''


### 리눅스용 카톡 ###
'''
현재 카카오톡은 리눅스를 공식적으로 지원하지 않습니다.
따라서 리눅스 기반의 우분투에서 윈도우 프로그램을 실행하기 위해서
Wine 이라는 소프트웨어가 필요합니다.

Wine은 윈도우 프로그램을 유닉스 계열 운영체에서 실행할 수 있는 호환성 계층(compatibility layer)입니다. PlayonLinux 또한 Wine을 기반으로 실행되게 되는데, PlayOnLinux를 기반으로 하지 않고 Wine을 직접사용하여 카카오톡을 설치하고 실행할 수 있습니다.



### 와인 설치 ###
$ sudo apt install wine-stable

Wine이 성공적으로 설치되었을 경우, 다음 명령어를 이용하여 환경을 초기화 해주시기 바랍니다.

$ WINEARCH=win32 WINEPREFIX=~/.wine wine wineboot



#### 와인 설정 ####

우분투 Wine 카카오톡 설치 하기 위해서는 Wine을 먼저 설정해 주셔야 하며, 윈도우 기본 라이브러리를 설치해 주셔야 합니다.
다음 명령어를 이용하여, Winetricks 라는 윈도우 라이브러리를 설치할 수 있는 스크립트를 다운 받습니다.

$ wget  https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
$ chmod +x winetricks
$ ./winetricks

그리고 다운 받은 스크립트를 실행하면,
"Select the default wineprefix" -> "OK" -> "Install a Windows DLL or component" -> "OK"

gdiplus, riched30, wmp9, msxml6 패키지를 설치합니다. - "OK"


#### 한글 폰트 설치 ####

윈도우가 설치된 PC에서 C:/Windows/Fonts 디렉토리에서 gulim.ttf 한글 폰트를 복사한 뒤에 ~/.wine/drive_c/windows/Fonts에 복사합니다. 폰트의 퍼미션은 644으로 지정해 주셔야 합니다. 그리고 ~/.wine/system.reg 파일을 엽니다.

다음과 같이 수정합니다.
"MS Shell Dlg"="Tahoma"      ---->   "MS Shell Dlg"="Gulim"
"MS Shell Dlg 2"="Tahoma"      ---->   "MS Shell Dlg"="Gulim"



# 우분투 카카오톡 설치 #

$ wine KakaoTalk_Setup.exe

GNOME 쉘을 다시 실행하거나, 재부팅 합니다.
우분투 카카오톡 한글 깨짐 또는 한글 입력이 안될 경우 언어셋 또는 한글 폰트등을 확인해 주시기 바랍니다.


#### 시스템 트레이 설정 ####

카카오톡이 실행되면서 [Wine Sytem Tray] 윈도우가 함께 생성됩니다. 이 생성된 윈도우를 GNOME 상단 패널에 붙이려면 다음 명령어를 이용하여 GNOME Shell Extension을 설치 합니다.

$ sudo apt install gnome-shell-extension-top-icons-plus

GNOME 쉘을 다시 실행하고, 검색에서 [Tweaks] 를 검색하여 실행합니다.

[Extensions] 탭에서 Topicons plus 라는 플러그인을 활성화 하면 패널에 붙은 것을 확인 하실 수 있으실 겁니다.

'''

