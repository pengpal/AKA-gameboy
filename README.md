# AKA gameboy

A snake game for the M5Stack, a small ESP32 board with a 320 x 240 screen. Four of us built it in 2020 for a Computer Programming class at KMITL.

<img src="picture/AKA.jpg" alt="Project poster with the game rules, flowchart and screenshots" width="480">

## How it plays

- Each round has one piece of food and one wall, placed at random.
- Eating the food scores 10 points and makes the snake longer.
- The wall then disappears, the next food appears where it stood, and a new wall shows up somewhere else.
- Hitting the wall or the edge of the screen ends the game and shows your score.

## Controls

The snake is steered from a computer keyboard over USB, not with the buttons on the M5Stack. Open a serial monitor at 115200 baud and type in lowercase:

| Key | Action |
| --- | --- |
| `w` | Up |
| `a` | Left |
| `s` | Down |
| `d` | Right |

Any of these keys, or the space bar, starts the game and leaves the game over screen.

## Run it

You need an M5Stack Core and [PlatformIO](https://platformio.org/).

```sh
git clone https://github.com/pengpal/aka-gameboy.git
cd aka-gameboy
pio run --target upload
pio device monitor
```

`platformio.ini` pins an older ESP32 platform because the M5Stack library no longer compiles on the newest one.

The comment at the top of `src/main.cpp` also lists lofi hip hop as a requirement for reading the code.

## How it works

The screen is split into a grid of 8-pixel squares. The snake is a doubly linked list with one node per square, so growing means adding a node to the tail. The main loop switches between three modes: start screen, play and game over.

<img src="picture/Untitled%20Diagram%20(1).jpg" alt="Flowchart of the main loop" width="420">

## Why M5Stack

The project began as ArduinoBoy, on an Arduino Uno with a separate screen and joystick. The Uno broke partway through, so we moved the game to the M5Stack.

## Team

[@pengpal](https://github.com/pengpal), [@DevJubjang](https://github.com/DevJubjang), [@chayanpx](https://github.com/chayanpx), [@lanzelotx](https://github.com/lanzelotx)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/aka-gameboy-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/aka-gameboy-dark.svg" alt="Back to pengpal's profile"></a>
