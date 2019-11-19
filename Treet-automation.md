## windows settings
4_basic_setting.cmd
```
@Echo off
setlocal

echo. 플래쉬업데이트 막기
echo. 윈도 7~8.1

if exist C:\Windows\System32\Macromed\Flash copy C:\ProgramData\TreeT\TreeTview\TreeTutil\mms.cfg C:\Windows\System32\Macromed\Flash
if exist C:\Windows\SysWOW64\Macromed\Flash copy C:\ProgramData\TreeT\TreeTview\TreeTutil\mms.cfg C:\Windows\SysWOW64\Macromed\Flash


echo. 바탕화면이미지변경
echo. 윈도 7~8.1

copy C:\ProgramData\TreeT\TreeTutil\wallpaper.jpg %USERPROFILE%\Pictures
reg add "HKCU\Control Panel\Desktop" /v Wallpaper /t REG_SZ /d %USERPROFILE%\Pictures\wallpaper.jpg /f

echo. 복구모드표시하지 않기
echo. 윈도 7~8.1

reagentc /disable


echo. 최대절전모드끄기
echo. 윈도 7~8.1

powercfg -h off


echo. 시작프로그램 정리

set UserStart="C:\Users\"%username%"\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup"
set StartUP="C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp"

echo. %UserStart%
DEL /F /Q %StartUP%\*
DEL /F /Q %UserStart%\*

explorer %StartUP%

pause
exit
```

## Windows 10 TWEAK
```
Windows Registry Editor Version 5.00

; 각 레지스트리 값 마다 앞에 붙은 (;) 기호를 삭제해 주면 등록이 되며
; 해당 기호를 붙이면 주석 처리가 되어 레지스트리에 등록하지 않고 그냥 건너 뜁니다.


; 자동 업데이트 (자동 = 4, 사용 안함 = 1)
; 업데이트를 다운로드 하지만 사용자가 원하는 시간에 설치 = 3
; 새 업데이트를 알리도록 하지만 다운로드 하거나 설치하지 않음 = 2
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate]
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU]
"NoAutoUpdate"=dword:00000001


; 윈도우8 종료 메뉴에서 절전 항목 비활성화
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Power]
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Power\PowerSettings]
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Power\PowerSettings\abfc2519-3608-4c2a-94ea-171b0ed546ab]
"ACSettingIndex"=dword:00000000

; 작업표시줄 "알림센터" 감추기
[HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Windows\Explorer]
"DisableNotificationCenter"=dword:00000001

; 작업표시줄 알림센터의 모든 메시지 비활성화
; 팁 알림 끄기
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\ContentDeliveryManager]
"SoftLandingEnabled"=dword:00000000

; 윈도우 에러 메세지 비활성
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SoftLanding]
"Enabled"=dword:00000000

; 앱 아이콘 표시안함 / 새알림 수 표시안함 / "Windows보안 센터 서비스 켜시오" 메세지 비활성화
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Notifications\Settings]
"NOC_GLOBAL_SETTING_BADGE_ENABLED"=dword:00000000

; 잠금장치에 경보, 알림 및 들어오는 전화 걸기를 비활성화
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Notifications\Settings]
"NOC_GLOBAL_SETTING_ALLOW_CRITICAL_TOASTS_ABOVE_LOCK"=dword:00000000

; 잠금화면에서 알림을 비활성화
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Notifications\Settings]
"NOC_GLOBAL_SETTING_ALLOW_TOASTS_ABOVE_LOCK"=dword:00000000

; 알림 도중 알림을 비활성화
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Notifications\Settings]
"NOC_GLOBAL_SETTING_SUPRESS_TOASTS_WHILE_DUPLICATING"=dword:00000000

; 응용프로그램 알림을 비활성화
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\PushNotifications]
"ToastEnabled"=dword:00000000
[HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\PushNotifications]
"NoToastApplicationNotification"=dword:00000001

; windows defender 끄기
;Enable하고싶으면 아래 "DisableAntSpyware"=- 로 하면된다
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender]
"DisableAntiSpyware"=dword:00000001
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Policy Manager]

; 바탕화면아이콘숨기기
[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\HideDesktopIcons\ClassicStartMenu]
"{645FF040-5081-101B-9F08-00AA002F954E}"=dword:00000001
[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\HideDesktopIcons\NewStartPanel]
;휴지통
"{645FF040-5081-101B-9F08-00AA002F954E}"=dword:00000001
;사용자폴더
"{59031a47-3f72-44a7-89c5-5595fe6b30ee}"=dword:00000001
;컴퓨터
"{20D04FE0-3AEA-1069-A2D8-08002B30309D}"=dword:00000001
;네트워크
"{F02C1A0D-BE21-4350-88B0-7367FC96EF3C}"=dword:00000001
;제어판
"{5399E694-6CE5-4D6C-8FCE-1D8870FDCBA0}"=dword:00000001

; 드라이브자동실행 방지
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer]
"NoDriveTypeAutoRun"=dword:000000ff
```


## ip setting
6_IP setting.cmd
```
setlocal
set StaticIP=

echo. 고정IP 셋업
echo. 원하시는 IP의 D class를 넣어주세요.

:REDO
set /p StaticIP_D=숫자를 입력하세요:
if "%StaticIP_D%" == "" goto REDO
set StaticIP=192.168.14.%StaticIP_D%

echo. 방금 입력하신 숫자는 %StaticIP% 입니다.

netsh interface ip show interfaces
set /p NIC=설정하려는 장치의 색인 번호 :

netsh interface ipv4 set address %NIC% static %StaticIP% 255.255.255.0
::netsh interface ipv4 set dnsservers %NIC% Static 168.126.63.1 primary
::netsh interface ipv4 add dnsservers %NIC% 116.84.243.20 index=2

ipconfig /flushdns

pause
exit
```
## treeTutil files 
```
│  4_기본셋팅.cmd
│  5_Windows10_TWEAK.REG
│  6_IP setting.cmd
│  enable-gpedit.bat
│  List.txt
│  mms.cfg
│  poweronall_log.txt
│  ProgramData.lnk
│  tree.txt
│  wallpaper.jpg
│  Windows7_TWEAK.REG
│  Windows8_TWEAK.REG
│  제어판.lnk
│  
├─1_Microsoft Visual C++ 2015 재배포 가능 패키지 Update 3
│      vc_redist.x64.exe
│      vc_redist.x86.exe
│      
├─2_UltraVNC
│      UltraVNC - 바로 가기.lnk
│      ultravnc.ini
│      UltraVNC_1_2_23_X64_Setup.exe
│      UltraVNC_1_2_23_X86_Setup.exe
│      
├─3_Notepad++
│      ChromeSetup.exe
│      npp.7.6.2.Installer.exe
│      npp.7.6.2.Installer.x64.exe
│      
├─7_Task Scheduler
│      backup.bat
│      db_backup.cmd
│      kioskbackup.xml
│      mailunpowered.bat
│      mailunpowered.xml
│      Monitorcontrol.xml
│      poweronall.bat
│      poweronall.xml
│      Task Scheduler.lnk
│      TreeTagent.xml
│      TreeTserver AutoStart.xml
│      TreeTview.xml
│      virtualbox.cmd
│      VirtualBox.xml
│      virtualbox_off.cmd
│      
├─HeidiSQL_10.2_32_Portable
│  │  gpl.txt
│  │  heidisql.exe
│  │  libeay32.dll
│  │  libiconv-2.dll
│  │  libintl-8.dll
│  │  libmariadb.dll
│  │  libmysql.dll
│  │  libpq.dll
│  │  license.txt
│  │  portable.lock
│  │  portable_settings.txt
│  │  ssleay32.dll
│  │  tabs.ini
│  │  
│  ├─Backups
│  │      query-tab-2019-07-18_14-19-00-304.sql
│  │      
│  ├─plugins
│  │      auth_gssapi_client.dll
│  │      caching_sha2_password.dll
│  │      dialog.dll
│  │      mysql_clear_password.dll
│  │      pvio_npipe.dll
│  │      pvio_shmem.dll
│  │      sha256_password.dll
│  │      
│  └─Snippets
├─RDPWrap
│      RDPWInst-v1.6.2.msi
│      RDPWrap-v1.6.2.zip
│      
├─WakeonLan
│      readme.txt
│      WakeMeOnLan.cfg
│      WakeMeOnLan.chm
│      WakeMeOnLan.exe
│      
└─타임가드
        AddValue - 흐믓, 뿌듯 그리고 편안함 - 네이버 블로그.webloc
        TimeGuardSetup322.exe
        TimeGuard_v322_무설치.zip

```