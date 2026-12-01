# Pico 2 W in C++

A free, hands-on book for programming the **Raspberry Pi Pico 2 W** in **modern C++** with the official Pico C/C++ SDK. It goes from blinking an LED to Wi-Fi, Bluetooth, PIO, DMA and dual-core control loops. It follows the chapter-by-chapter style of the Rust book [Pico Pico](https://pico.implrust.com), with every example written in C++17 instead. It uses no Arduino layer.

## What's inside

- **65 chapters** in 11 parts: setup, C++ on bare metal, debugging, GPIO, timers, PWM, analog, UART/I2C/SPI devices, RP2350 special hardware, wireless, and projects.
- **54 complete example programs**, all built against Pico SDK 2.3.1 for `pico2_w` with `-Wall -Wextra` and zero warnings.
- Wiring tables, diagrams, a full pinout, and troubleshooting notes for every component.
- Built-in calculators: PWM frequency, LED resistor, voltage divider, thermistor coefficients, LCD custom characters, and image to C++ array.
- Full-text search, and a Copy button on every code block.

## Why it's useful

- **One place for everything.** The official docs, examples and datasheets are spread across many PDFs and repositories. This book ties them together in learning order.
- **It's current.** It covers the VS Code extension workflow and SDK 2.3 features like `pico_status_led` and `pico_low_power`. It also covers RP2350 gotchas that older tutorials miss: erratum E9 (internal pull-downs), the E10 flash sector, and the peripheral clock changing after overclocking.
- **It's real C++.** It shows zero-cost classes, `constexpr` tables, RAII and safe interrupt handling, with measured costs of language features (for example, `<iostream>` adds 282 KB).
- **Its drivers are reusable.** You can drop them into your own projects: MPU-6050, SSD1306, LCD1602, MAX7219, ILI9488 with DMA, RC522, WS2812 with PIO, and a flash settings store.
- **It builds up to real projects.** These include a digital spirit level and a quadcopter flight-controller skeleton.

## How to use it

Open `pico2w-cpp-book.html` in any browser. It works offline. Start with **Introduction**, then **Development Environment** and **Quick Start**, then pick chapters in any order. The example code is in `pico2w-cpp-examples.zip`, and its README explains how to build every program.
