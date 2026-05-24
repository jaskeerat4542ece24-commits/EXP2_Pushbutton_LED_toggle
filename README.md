# STM32 GPIO Control: LED Toggling via Push Button

This repository contains an embedded C project developed for the **STM32 Nucleo-F446RE** development board. The project demonstrates the fundamentals of General Purpose Input/Output (GPIO) interfacing by configuring an onboard push button as a digital input to toggle the state of an onboard user LED with basic software debouncing.

---

## Project Overview

The objective of this project is to sample the state of a physical push button and use it to control an LED. 
* **Input:** Onboard User Push Button (`PC13`)
* **Output:** Onboard Green User LED (`PA5`)

When the button at `PC13` is pressed, it pulls the pin state to `LOW` (0). The microcontroller detects this transition and toggles the state of the LED on `PA5` using the STM32 Hardware Abstraction Layer (HAL) API.

---

## Hardware Requirements

* **Development Board:** STM32 Nucleo-F446RE (ARM Cortex-M4)
* **Connectivity:** USB Type-A to Mini-B cable (for programming and debugging)

---

## Software & Tools

* **STM32CubeMX:** For graphical clock configuration and peripheral pin mapping initialization.
* **STM32CubeIDE:** The main Integrated Development Environment (IDE) used for writing code, building binary/hex files, and flashing the MCU.

---

##  Hardware Configuration Details

The GPIO pins are mapped according to the Nucleo-F446RE board specification:

| Peripheral | MCU Pin | Configuration Mode | Default State |
| :--- | :--- | :--- | :--- |
| **User LED (LD2)** | `PA5` | GPIO Output (Push-Pull) | LOW (OFF) |
| **Push Button (B1)** | `PC13` | GPIO Input | HIGH (External Pull-up) |

### Clock Configuration
* **Source:** Internal clock source configured via `RCC` (Bypass mode).
* **Frequency:** System clock optimized to the maximum frequency supported by the internal oscillator setup.

---

##  Code Structure & Implementation

The core logic resides inside the infinite `while(1)` loop in the `main.c` file. 

```c
while (1)
{
    // Read the onboard user button state (PC13)
    if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == 0) // Pressed = Logic LOW
    {
        // Toggle the state of the onboard LED (PA5)
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5); 
        
        // Simple software debounce delay
        HAL_Delay(200); 
    }
}
