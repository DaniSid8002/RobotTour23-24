ORP Salt Concentration SensorAn oxidation-reduction potential (ORP) galvanic cell sensor wired to an Arduino UNO that estimates sodium chloride ($\text{NaCl}$) concentration from $0$ to $5,000\text{ ppm}$ and reports the reading on the serial monitor and with range LEDs.Status: Completed (2024–2025). The Arduino readout sketches are kept in a private repository, and the full build/calibration process is documented in a 32-page engineering design log.Signal ChainGalvanic Cell (Cu / Ag wire + CuSO4 salt bridge)
        │
        ▼
Arduino UNO 10-bit Analog Input (0–1023)
        │
        ▼
Voltage Conversion:  V = reading * 5.0 / 1023
        │
        ▼
4th-Order Polynomial Calibration Model  (valid 0.166–0.240 V)
        │
        ▼
Estimated NaCl Concentration (ppm)
        ├── Serial Monitor readout (raw reading, voltage, ppm)
        └── Range LED indicator (Green / Red / Blue)
Calibration ModelThe probe was calibrated against 11 standard $\text{NaCl}$ solutions from $0$ to $5,000\text{ ppm}$ in $500\text{ ppm}$ steps. An earlier version of the sketch used a straight-line conversion:$$p = 50000v - 68000$$Because a linear fit was not accurate enough across the probe's response curve, the later readout uses a fourth-order polynomial fit:$$p = -273086214v^4 + 216825407v^3 - 63372769v^2 + 8135828v - 388707$$where $v$ is voltage in volts ($\text{V}$) and $p$ is concentration in $\text{ppm}$ $\text{NaCl}$.Valid range: This fit is only valid inside the calibrated window of $0.166\text{ V}$ to $0.240\text{ V}$. Outside that window, the polynomial diverges and readings should not be trusted.LED Range IndicatorsLED ColorConcentration Range (ppm\text{ppm}ppm NaCl\text{NaCl}NaCl)Green$0 \text{ to } 1,000$Red$1,000.1 \text{ to } 2,500$Blue$2,500.1 \text{ to } 5,000$All OffOutside $0 \text{–} 5,000$Hardware & MaterialsMicrocontroller: Arduino UNO (10-bit ADC)Probe: Copper and silver wire electrodes with a $\text{CuSO}_4$ salt bridgeIndicators: Green, Red, and Blue LEDs (with current-limiting resistors)Standards: 11 $\text{NaCl}$ solutions ($0, 500, 1000, \dots, 5000\text{ ppm}$)What the Arduino Sketch DoesReads the analog pin from the galvanic cell.Converts the 10-bit integer reading to volts using $v = \text{reading} \times 5.0 / 1023$.Applies the 4th-order polynomial model to calculate estimated $\text{ppm}$.Prints the raw sensor reading, voltage, and $\text{ppm}$ value to the Serial Monitor.Lights the LED matching the concentration band (or turns all LEDs off if out of range).Lessons LearnedA straight-line conversion was not enough for this galvanic cell; moving to a 4th-order polynomial captured the curve across the calibrated standards.Empirical polynomial fits are strictly bounded—documenting the valid voltage range ($0.166\text{–}0.240\text{ V}$) prevents misleading extrapolation.AuthorDaniyal Siddiquie — Mechanical Engineering @ Georgia TechGitHub | LinkedIn
> Open this page at [https://danisid8002.github.io/robottour23-24/](https://danisid8002.github.io/robottour23-24/)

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
