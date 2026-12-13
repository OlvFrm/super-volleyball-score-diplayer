# Volleyball score displayer

## The project

### The rules

Welcome to the repertory of one volleyball passionate guy's personal project!  
One simple idea :

***Learn and practice by doing!***

As the goal is to **improve** and to **understand**, I have set this restriction:

***No AI allowed during all the process.***  
(Yes, even for this README o.O)

### Skill set

This project aims to improve my engineering skills, to be able to define, create, build, test and debug complete and concrete projects. This uses several skills, like:

- Specifications
- Code architecture & development
- Electronic design
- Soldering
- PCB layout
- 3D model and printing
- Laser cutting machine
- Assembling and building

# Advancement

## Part 1: the prototype

Today, the first prototype is finished. This is a good base for the next iteration.

### How it is done

Here is a quick summary of used technologies for this first prototype.

| Solution | Why |
|---|---|
| Arduino Uno & C++ | simple, well know, already have one |
| ws2812b LEDs   | commonly used, library available, serial command |
| Opal plexiglass for LED diffuser | robust, uniform |
| 3D printed LEDs holders | modular |
| Wooden box |  I like wooden stuff |

### Result

![prototype1](images/PXL_20261019_050259364.jpg)
![prototype2](images/PXL_20261019_045933249.jpg)
![prototype3](images/PXL_20261017_104136810.jpg)

Finally, the key improvements for the next generation are:
- Better plexiglass separation
- Better light sealing
- More ergonomic box
- Easier personalization

## Part 2: A new version!

The main goal for this part is to make the design **more compact, transportable and on battery**. My objective is also to enable **basic control and personalization** through a BLE app.

### MCU choice

As the goal is to have a basic BLE system, the [ESP32](https://products.espressif.com/api/user/file/Espressif_SoC_Product_Portfolio.pdf) is the most common choice for this project.

I finally chose *for the testing and prototyping* the ESP32-C6 as it is more recent and more versatile than the C3, H2 or H4. It can also be reused for further projects that would need more than this one. I've taken the original dev board form [Espressif](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html).

### Schematic bloc diagram

Here is the first idea about all the electronical components needed.

![block_diagram](images/block_diagram.png)

### Box design

A simple drawing before 3D modelling.

![box_drawing](images/box_drawing.png)

