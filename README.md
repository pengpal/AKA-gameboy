<div align="center">

<img src="icon.svg" alt="" width="112">

# AKA gameboy

Let's enjoy a snake game on the M5Stack, a small ESP32 board with a 320 x 240 screen.

`C++` `Arduino framework` `ESP32` `M5Stack` `PlatformIO`

</div>

<p align="center"><img src="picture/AKA.jpg" alt="Project poster with the game rules, flowchart and screenshots" width="360"></p>

The goal was game code that could move to any board on the Arduino framework by changing only the display library. Four of us built it in 2020 for a Computer Programming class at KMITL.

## Quick start

You need an M5Stack Core and [PlatformIO](https://platformio.org/).

```sh
git clone https://github.com/pengpal/aka-gameboy.git
cd aka-gameboy
pio run --target upload
pio device monitor
```

`platformio.ini` pins an older ESP32 platform because the M5Stack library no longer compiles on the newest one.

The comment at the top of `src/main.cpp` lists what you need to read the code: PlatformIO, the M5Stack library and some lofi hip hop.

## Controls

The snake is steered from a computer keyboard over USB, not with the buttons on the M5Stack. Open a serial monitor at 115200 baud and type in lowercase:

| Key | Action |
| --- | --- |
| `w` | Up |
| `a` | Left |
| `s` | Down |
| `d` | Right |

Any of these keys, or the space bar, starts the game and leaves the game over screen.

## How it works

- Each round has one piece of food and one wall, placed at random.
- Eating the food scores 10 points and makes the snake longer. The wall disappears, the next food appears where it stood, and a new wall shows up somewhere else.
- Hitting the wall or the edge of the screen ends the game.

The screen is a grid of 40 x 30 squares, 8 pixels each. The snake is a doubly linked list with one node per square:

```cpp
struct Node
{
    int row;
    int col;
    int direction;
    struct Node *next;
    struct Node *prev;
};
```

About every 150 ms, each node takes the direction of the node in front of it and moves one square. Only the head and the old tail are redrawn, so the screen never needs a full refresh during play.

The main loop is a state machine with three modes: start screen, play and game over.

<img src="picture/Untitled%20Diagram%20(1).jpg" alt="Flowchart of the main loop" width="420">

The project began as ArduinoBoy, on an Arduino Uno with a separate screen and joystick. The Uno broke partway through, so we moved the game to the M5Stack.

## Team

[@pengpal](https://github.com/pengpal), [@JubjangDevper](https://github.com/JubjangDevper), [@chayanpx](https://github.com/chayanpx), [@lanzelotx](https://github.com/lanzelotx)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/aka-gameboy-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/aka-gameboy-dark.svg" alt="Back to pengpal's profile"></a>
