# Circuit Playground Gauntlet

Complete a series of small programming challenges using the Circuit Playground Express. Each challenge focuses on using different combinations of built-in sensors, buttons, NeoPixels, and the speaker to create an interactive program.

Each challenge has its own folder containing a starter `code.py` file. The specific instructions for each challenge are included at the top of its starter file.

## Circuit Playground Helpers

### Circuit Playground Documentation

Instead of slides for how to run the code, for libraries I find it much more helpful to link documentation and go through it together. In this specific repository, there are slides to help you get set up.

[Circuit Playground Documentation](https://docs.circuitpython.org/projects/circuitplayground/en/2.0.4/api.html)

### Libraries to Copy / Paste

Install the following packages with the PyCharm Package Manager. You will need to do this for every project.

```
circuitpython-stubs
```
```
adafruit-circuitpython-circuitplayground
```
```
adafruit-circuitpython-hid
```
```
adafruit-circuitpython-lis3dh
```
```
adafruit-circuitpython-thermistor
```
```
adafruit-circuitpython-neopixel
```

### Finding COM Ports

To find which COM port your Circuit Playground Express is plugged into, run the following command in your terminal:

```
Get-CimInstance Win32_PnPEntity | Where-Object { $_.Name -like '*USB* (COM*' } | Select-Object -ExpandProperty Name
```

## Basic Premise

Complete eight challenges that demonstrate your ability to collect input from the Circuit Playground Express, process that input, and control its outputs.

## Basic File Structure

```text
basic/
├── 1 - Shakeable D6/
│   └── code.py
├── 2 - Nursery Rhyme Music Player/
│   └── code.py
├── 3 - Photoresistor Night Light/
│   └── code.py
├── 4 - Capacitive Touch Light Show/
│   └── code.py
├── 5 - Level Indicator/
│   └── code.py
├── 6 - Button Counter/
│   └── code.py
├── 7 - Accelerometer Color Mixer/
│   └── code.py
└── 8 - Spinning Rainbow NeoPixels/
    └── code.py
```

## Basic Requirements

- [ ] **Shakeable D6:** Roll a six-sided die by shaking the Circuit Playground and display the result using the NeoPixels.
- [ ] **Nursery Rhyme Music Player:** Play a recognizable tune note by note using the built-in speaker when either button is pressed.
- [ ] **Photoresistor Night Light:** Automatically turn the NeoPixels on or off based on the amount of light detected.
- [ ] **Capacitive Touch Light Show:** Use each capacitive touch pad to toggle its associated NeoPixels on and off.
- [ ] **Level Indicator:** Use the X and Y accelerometer values to indicate whether the Circuit Playground is level and which direction it is tilted, using both light and sound.
- [ ] **Button Counter:** Use the buttons to increase and decrease a counter, displaying its place values using different NeoPixel colors.
- [ ] **Accelerometer Color Mixer:** Map the X, Y, and Z accelerometer values to the red, green, and blue components of the NeoPixel color.
- [ ] **Spinning Rainbow NeoPixels:** Create a rotating rainbow animation that changes direction based on the position of the slide switch.

Complete each challenge in its corresponding `code.py` file. To test a challenge, copy its `code.py` to the Circuit Playground Express and verify that it behaves as described in the task overview.

> Fully completing the Basic Requirements earns **16/20 marks, or 80%**.

## Basic Assessment — 16 Marks

| Challenge | Marks |
|---|---:|
| Shakeable D6 | 2 |
| Nursery Rhyme Music Player | 2 |
| Photoresistor Night Light | 2 |
| Capacitive Touch Light Show | 2 |
| Level Indicator | 2 |
| Button Counter | 2 |
| Accelerometer Color Mixer | 2 |
| Spinning Rainbow NeoPixels | 2 |
| **Total** | **16** |

**Level Indicator clarification:** Negative tilt occurs when the corresponding axis value is less than `-1`. Values from `-1` to `1`, inclusive, are inside the deadzone.

## Advanced Premise

Complete two additional challenges that require you to manage multiple inputs, track the state of a program, and process data over time.

Unlike the Basic challenges, these challenges require the Circuit Playground Express to respond differently depending on its current state and the order in which inputs are received.

## Advanced File Structure

```text
advanced/
├── 1 - Reaction Game/
│   └── code.py
└── 2 - Binary Number Converter/
    └── code.py
```

## Advanced Requirements

- [ ] **Reaction Game:** Create a two-player reaction game in which players compete to press their button first after the NeoPixels turn white. Pressing a button before the signal results in an immediate loss.
- [ ] **Binary Number Converter:** Use Button A to enter binary zeros and Button B to enter binary ones. Display the ten-bit binary number on the NeoPixels and print its decimal equivalent to the terminal once all ten bits have been entered.

Follow the detailed task overview in each starter file.

## Advanced Assessment — 4 Marks

| Challenge | Marks |
|---|---:|
| Reaction Game | 2 |
| Binary Number Converter | 2 |
| **Total** | **4** |
