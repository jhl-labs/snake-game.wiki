
# MSYS2 MINGW64 환경에서 필요 package 설치
```
$ pacman -Syu

$ pacman -S --needed mingw-w64-x86_64-raylib \
                 mingw-w64-x86_64-gcc \
                 mingw-w64-x86_64-cmake \
                 mingw-w64-x86_64-make \
                 mingw-w64-x86_64-pkg-config \
                 git
```

# Git SCM 환경 준비
[설치 링크](https://git-scm.com/)

# claude code 설치를 위해서는 아래 명령을 powershell 에서 실행 
<img width="338" height="72" alt="image" src="https://github.com/user-attachments/assets/4fa0dba9-7699-4aa2-acd6-da679a67e594" />

```
irm https://claude.ai/install.ps1 | iex
```
_설치가 안될 경우 https://github.com/jhl-labs/snake-game/releases/download/v1.1.0/claude.exe 를 받아서 직접 실행_

### 위 커맨드 명령으로 claude code 설치했을 경우 claude 커맨드 실행시키기 위해 환경 변수 설정 필요
> <img width="299" height="48" alt="image" src="https://github.com/user-attachments/assets/5c3b8d3e-05de-4224-bbbd-9abcfa2d0254" />
> <img width="517" height="495" alt="image" src="https://github.com/user-attachments/assets/c274efe5-c5e5-4368-9987-1059de9f9534" />
> <img width="791" height="613" alt="image" src="https://github.com/user-attachments/assets/da754913-7948-48eb-956a-454699446ea8" />


# msys64 bin Path를 환경변수에 설정 필요
<img width="299" height="48" alt="image" src="https://github.com/user-attachments/assets/5c3b8d3e-05de-4224-bbbd-9abcfa2d0254" />
<img width="1086" height="1049" alt="image" src="https://github.com/user-attachments/assets/ba56f0b1-c247-44bd-9b1d-75d73fe220ed" />


# Claude Code 로그인 정보 삭제 방법

  Claude Code에는 명시적인 로그아웃 명령어가 없습니다. 저장된 인증 정보를 직접 삭제해야 합니다.

  Windows에서 삭제

  PowerShell:
```
  Remove-Item -Path "$env:USERPROFILE\.claude" -Recurse -Force
  Remove-Item -Path "$env:USERPROFILE\.claude.json" -Force
```
  CMD:
```
  rmdir /s /q "%USERPROFILE%\.claude"
  del "%USERPROFILE%\.claude.json"
```

  재로그인

  삭제 후 claude 명령어를 실행하면 새로운 로그인 프로세스가 시작됩니다.

  주의

  이 작업은 저장된 모든 설정, 허용된 도구 규칙, MCP 서버 구성, 세션 기록이 삭제됩니다.


# Cursor 로그아웃 방법

* 설정 메뉴를 통한 로그아웃
* 가장 일반적인 방법은 다음과 같습니다: 
* Cursor 애플리케이션을 엽니다.
* 상단 메뉴에서 File (파일) > Preferences (환경 설정) > Settings (설정)으로 이동하거나, Ctrl + , (Windows/Linux) 또는 Cmd + , (Mac) 단축키를 눌러 설정을 엽니다.
* 설정 페이지에서 General (일반) 탭을 선택합니다.
* General 페이지 하단으로 스크롤하여 Log Out (로그아웃) 버튼을 클릭합니다. 