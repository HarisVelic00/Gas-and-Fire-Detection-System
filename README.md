# Gas and Fire Detection System (STM32 + Proteus)

A real-time safety system simulated in Proteus. A gas sensor starts a ventilation fan and a fire sensor sets off an alarm, while an LCD shows what is detected.

Made with Proteus, Keil µVision and STM32CubeMX for the STM32F103C6.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/idle.png" width="100%" alt="Nothing detected"><br><sub>Nothing detected</sub></td>
    <td width="50%" align="center"><img src="images/gas-and-fire.png" width="100%" alt="Gas and fire detected"><br><sub>Gas and fire detected</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><img src="images/gas.png" width="100%" alt="Gas detected only"><br><sub>Gas detected only</sub></td>
    <td width="50%" align="center"><img src="images/fire.png" width="100%" alt="Fire detected only"><br><sub>Fire detected only</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    G[MQ-2 gas sensor] --> PA3
    F[Flame sensor] --> PA4
    PA3 & PA4 --> M[STM32F103C6]
    PA3 -. interrupt .-> M
    M -- PA1, PA2 --> GA[Fan, red LED, buzzer]
    M -- PA9 --> FA[Orange LED, buzzer]
    M -- PA6 --> GL[Green LED]
    M -- PB10-PB15 --> L[LCD]
```

- **Gas detected:** the fan starts, the red LED and buzzer turn on, and the LCD shows `GAS DETECTED: Y` and `FAN ACTIVATED!`.
- **Fire detected:** the orange LED and buzzer turn on, and the LCD shows `FIRE DETECTED: Y`.
- **Green LED (interrupt demo):** PA3 is also set up as an external interrupt. Every time the gas sensor output goes from 0 to 1, the interrupt handler runs and toggles the green LED on PA6, so it flips on at one detection and off at the next. It does not show whether gas is present right now; the LCD, fan and red LED do that. The handler is `HAL_GPIO_EXTI_Callback` in `Core/Src/main.c`.

The fan, gas alarm and fire alarm outputs are active low, so a pin goes low to switch its device on. The green LED on PA6 is only toggled by the interrupt.

| Pin          | Connected to                       |
| ------------ | ---------------------------------- |
| PA1          | Fan                                |
| PA2          | Gas alarm (red LED and buzzer)     |
| PA3          | Gas sensor OUT (also an interrupt) |
| PA4          | Flame sensor OUT                   |
| PA6          | Green LED (toggled by the PA3 interrupt) |
| PA9          | Fire alarm (orange LED and buzzer) |
| PB10, PB11   | LCD RS, E                          |
| PB12 to PB15 | LCD D4 to D7                       |

## Requirements

- [Proteus](https://www.labcenter.com/) 9 or newer. The project file was saved with version 9, so older versions may not open it.
- [Keil µVision](https://www.keil.com/) only if you want to rebuild the firmware. The compiled `.hex` is already included.

## Install the sensor libraries

Proteus has no MQ-2 or flame sensor, so the project uses third-party models from [The Engineering Projects](https://www.theengineeringprojects.com/). Their files are in `proteus-libraries/`.

1. Close Proteus.
2. Copy **all six files** from `proteus-libraries/` into the Proteus library folder:
   - `GasSensorsTEP.LIB`, `GasSensorsTEP.IDX`, `GasSensorTEP.HEX`
   - `FlameSensorTEP.LIB`, `FlameSensorTEP.IDX`, `FlameSensorTEP.HEX`

   The folder is usually:

   ```
   C:\ProgramData\Labcenter Electronics\Proteus 9 Professional\Library
   ```

   (or `Proteus 8 Professional\LIBRARY`). `ProgramData` is hidden in File Explorer, type the path in the address bar. You need administrator permission to copy there.

3. Start Proteus again.
4. **Set the sensors' program files.** Open the project and do this for each of the two sensors: double-click it, click the folder icon next to "Program File" and select its `.HEX` file.
   - MQ-2 gas sensor: `GasSensorTEP.HEX`
   - Flame sensor: `FlameSensorTEP.HEX`

   Choose the copies you placed in the Proteus library folder, or the ones in this project's `proteus-libraries` folder.

## Run the simulation

1. Open `FlameGas.pdsprj`.
2. Press **Play**. The firmware is loaded from `MDK-ARM/FlameGas/FlameGas.hex`.
3. Click the small test pins on the MQ-2 and the flame sensor to switch each between 1 (detected) and 0.

If a sensor is missing, the library files are not installed. If a sensor does nothing, its Program File is not set (see step 4 above). If the microcontroller shows a program error, check that the `.hex` path is still correct.

## Rebuild the firmware

Open `MDK-ARM/FlameGas.uvprojx` in Keil and press **F7**. To regenerate the project, use `FlameGas.ioc` in STM32CubeMX.

## Project structure

```
Core/                    Application code (main.c)
Drivers/                 STM32 HAL and CMSIS
MDK-ARM/                 Keil project, LCD driver and compiled .hex
proteus-libraries/       Gas and flame sensor models for Proteus
images/                  Simulation screenshots
FlameGas.pdsprj          Proteus project
FlameGas.ioc             STM32CubeMX configuration
```

## Credits

The sensor models come from The Engineering Projects. The LCD driver is `lcd_txt.c`.
