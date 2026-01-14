
## Make 없어도 빌드 해보는 방법

```
mkdir -p bin
gcc src/main.o src/game.o src/snake.o src/food.o src/renderer.o -o bin/snake.exe -Llib -lraylib -lopengl32 -lgdi32 -lwinmm
```

## WSL에서 빌드 시 필요한 설치
```
sudo apt-get install -y libgl1-mesa-dev libxrandr-dev libxi-dev libxcursor-dev libxinerama-dev
```


```
$ pacman -Syu

$ pacman -S --needed mingw-w64-x86_64-raylib \
                 mingw-w64-x86_64-gcc \
                 mingw-w64-x86_64-cmake \
                 mingw-w64-x86_64-make \
                 mingw-w64-x86_64-pkg-config


```