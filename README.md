# Science Olympiad Robot Tour (2023–2024)

A MakeCode micro:bit program for **Science Olympiad Robot Tour**. The robot drives, stops, and turns on a timed sequence while the micro:bit LED display shows which step of the run is active.

## How the Run Is Sequenced

Button **A** turns the motors on. From there, the loop checks elapsed running time (`input.runningTime()`) and switches motion inside each time window:

- **0 to 5.0 s** — LED shows `2`, motors turn on, robot drives straight in small steps (`motion.driveStraight(5)`)
- **At 5.0 s** — LED shows `3`, motors stop
- **5.0 to 10.5 s** — LED shows `4`, motors turn on, robot turns right in small steps (`motion.turnRight(5)`)
- **After 10.5 s** — LED shows `5` and the program pauses (commented lines in `main.ts` show an earlier test for turning and driving again)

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
