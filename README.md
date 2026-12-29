# Science Olympiad Robot Tour (micro:bit)

A MakeCode TypeScript program for the **Science Olympiad Robot Tour** event (2023–2024). It runs on a BBC micro:bit and uses a timed sequence to drive straight, stop, and turn right—no field sensors required. The onboard LED matrix displays the active step number so you can follow the run while the robot moves.

This project is published on MakeCode and can also be imported directly as a micro:bit extension.

## Run Sequence

Press **Button A** to power on the motors. The `basic.forever` loop checks `input.runningTime()` and executes each motion inside its time window:

| Elapsed Time | LED Display | Motor State | Action |
| :--- | :---: | :---: | :--- |
| $0\text{ ms} \text{ – } 4999\text{ ms}$ | `2` | ON | Drive straight in small steps (`driveStraight(5)`) |
| $5000\text{ ms}$ | `3` | OFF | Stop motors |
| $5001\text{ ms} \text{ – } 10499\text{ ms}$ | `4` | ON | Turn right in small steps (`turnRight(5)`) |
| $\ge 10500\text{ ms}$ | `5` | OFF | Pause (end of run) |

Commented-out lines near the end of `main.ts` show an earlier iteration testing an additional turn and straight segment.

## Setup & Usage

1. Open [MakeCode for micro:bit](https://makecode.microbit.org/).
2. Import this repository URL (`https://github.com/danisid8002/robottour23-24`) as a project or extension.
3. Flash to your micro:bit or test in the built-in MakeCode simulator.
4. Press **Button A** to start the sequence.

## Source (`main.ts`)

```ts
input.onButtonPressed(Button.A, function () {
    motion.setPowers(MotorPower.ON)
})
basic.forever(function () {
    while (input.runningTime() < 5000) {
        basic.showNumber(2)
        motion.setPowers(MotorPower.ON)
        motion.driveStraight(5)
    }
    while (input.runningTime() == 5000) {
        basic.showNumber(3)
        motion.setPowers(MotorPower.OFF)
    }
    motion.setPowers(MotorPower.OFF)
    while (input.runningTime() > 5000 && input.runningTime() < 10500) {
        basic.showNumber(4)
        motion.setPowers(MotorPower.ON)
        motion.turnRight(5)
    }
    basic.showNumber(5)
    basic.pause(1000)
    // motion.turnRight(10)
    // while (input.runningTime() < 500) {
    // motion.driveStraight(10)
    // }
    basic.pause(1000)
})
## Use as Extension

This repository can be added as an **extension** in MakeCode.

* open [https://makecode.microbit.org/](https://makecode.microbit.org/)
* click on **New Project**
* click on **Extensions** under the gearwheel menu
* search for **https://github.com/danisid8002/robottour23-24** and import

## Edit this project

To edit this repository in MakeCode.

* open [https://makecode.microbit.org/](https://makecode.microbit.org/)
* click on **Import** then click on **Import URL**
* paste **https://github.com/danisid8002/robottour23-24** and click import

#### Metadata (used for search, rendering)

* for PXT/microbit
<script src="https://makecode.com/gh-pages-embed.js"></script><script>makeCodeRender("{{ site.makecode.home_url }}", "{{ site.github.owner_name }}/{{ site.github.repository_name }}");</script>
