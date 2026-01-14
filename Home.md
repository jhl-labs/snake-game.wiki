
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
### * <img width="299" height="48" alt="image" src="https://github.com/user-attachments/assets/5c3b8d3e-05de-4224-bbbd-9abcfa2d0254" />
### * <img width="517" height="495" alt="image" src="https://github.com/user-attachments/assets/c274efe5-c5e5-4368-9987-1059de9f9534" />
### * <img width="791" height="613" alt="image" src="https://github.com/user-attachments/assets/da754913-7948-48eb-956a-454699446ea8" />


# msys64 bin Path를 환경변수에 설정 필요
<img width="299" height="48" alt="image" src="https://github.com/user-attachments/assets/5c3b8d3e-05de-4224-bbbd-9abcfa2d0254" />
<img width="1086" height="1049" alt="image" src="https://github.com/user-attachments/assets/ba56f0b1-c247-44bd-9b1d-75d73fe220ed" />
