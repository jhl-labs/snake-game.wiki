```
mkdir -p bin
gcc src/main.o src/game.o src/snake.o src/food.o src/renderer.o -o bin/snake.exe -Llib -lraylib -lopengl32 -lgdi32 -lwinmm
```