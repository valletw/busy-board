# Assembly guide

You need to get the following parts to fully assemble the Busy Board.

**Electronics**:

- 1x PCB assembled with all components
- 1x Lipo 3.7V battery

**Mechanicals**:

- 2x springs 3x5mm (3 mm diameter, 5 mm length)
- 2x springs 3x10mm (3 mm diameter, 10 mm length)
- 9x screws M2.5x6mm
- 30cm string or small rope
- 1x Top case
- 1x Bottom case
- 7x LED guide "mono"
- 7x LED reflector "mono"
- 7x LED guide "segment"
- 7x LED reflector "segment"
- 1x LED guide "RGB"
- 1x LED reflector "RGB"
- 1x LED guide "bar"
- 1x LED reflector "bar"
- 1x button "power"
- 1x key
- 1x plug
- 1x button "barrel"
- 1x button "push"
- 1x button "rotary"
- 1x button "wire"
- 1x button "rocker"
- 1x button "toggle"
- 4x button locks (for rocker and toggle)
- 3x button "RGB"
- 1x button "display selector"
- 1x button "display speed"
- 1x button "display manual"
- 1x intermediate "display speed"
- 3x intermediate "RGB"

![Parts](img/parts-full.jpg)

## PCB settings

There are three settings on the PCB:

- Battery maximum charge (red DIP switch)
- Clock frequency (blue square)
- PWM duty cycle for all LED (except RGB LEDs)(purple square)

<img alt="PCB settings" src="img/pcb-settings.jpg" height="350">

### Battery

Battery charge can be set depending on the battery you choose and its standard
current charge. **Do not go higher than the maximum current charge of your
battery.** You can select between these options:

- 130 mA
- 300 mA
- 580 mA
- 900 mA

**Caution**: Only one switch must be slid to "ON". If you select multiple options,
the maximum charge compute will not match the value and might damage your battery.

Example:

    EEMB Lipo 3.7V battery - LP403058
    - Typical capacity: 500 mAh
    - Maximum charge current: 500 mA
    - Maximum loading current (peak/constant): 1 A / 0.5 A

    Option to choose: 300 mA (fastest charge) or 130 mA (less than maximum charge current).
    => 580 mA and 900 mA options will exceed the maximum charge current (500 mA).


### Clock frequency

Clock frequency is used to generate the display speed and PWM frequency for the
LEDs. It can be set with the rotary switch `OSC` and checked with the test point
`OSC_512`. Use an oscilloscope and rotate the switch to match as close as possible
to 512 Hz (ground is available near the USB connector).

### PWM duty cycle

PWM duty cycle allow to control the consumption of the busy board: increase or
decrease brightness. It can be set with the rotary switch `PWM` and checked with
the test point `LED_PWM`. Rotate the switch with some LEDs powered and check that
the brightness is the one you want. Also, you can take a scope to set an exact
value (ground is available near the USB connector).

## LED

You need to assemble LED guides with their reflectors.

1. Get all LED guides and reflectors

    <img alt="All parts" src="img/parts-all.jpg" height="300">

2. Assemble them one by one

    <img alt="LED guide" src="img/parts-all-assembled.jpg" height="300">

3. Get the top case

    <img alt="Top case" src="img/parts-top-empty.jpg" height="300">

4. Add them to the top case

    <img alt="LED on top" src="img/parts-top-led.jpg" height="300">

**Caution**: Ensure all LED guides are well pushed inside the top case or it will
be difficult to assemble the PCB and the bottom case at the end.

## RGB buttons

The RGB buttons match the electronic with intermediate parts.

1. Get intermediate parts and put them in the holes

    <img alt="RGB intermediate" src="img/parts-rgb-1.jpg" height="300">

2. Flip the top case

    <img alt="RGB top" src="img/parts-rgb-2.jpg" height="300">

3. Add RGB top part (check order)

    <img alt="RGB assembled" src="img/parts-rgb-3.jpg" height="300">

Note: If intermediate and top part doesn't match well, use sand paper and/or liquid
glue to fix them.

## Rocker and toggle buttons

The rocker and toggle buttons are roughly the same: they rotate up and down to
trigger the electronic.

1. Get rocker and toggle buttons
    - Rocker button will be on top middle (from bottom view)
    - Toggle button will be on top left (from bottom view)

    <img alt="Rocker Toggle position" src="img/parts-rocker-1.jpg" height="300">

2. Get lock part (2 per button) and slide them to the top case

    <img alt="Rocker Toggle locked" src="img/parts-rocker-2.jpg" height="300">

3. Flip the top case to control the position

    <img alt="Rocker Toggle top" src="img/parts-rocker-3.jpg" height="300">

## Key and rotary buttons

The key and rotary buttons are roughly the same: they rotate left and right to
trigger the electronic.

1. Get key and rotary buttons
    - Key button will be on top right (from bottom view)
    - Rotary button will be on bottom left (from bottom view)

    <img alt="Key Rotary position" src="img/parts-key-1.jpg" height="300">

2. Put the buttons inside the top case and rotate them to the left

    <img alt="Key Rotary locked" src="img/parts-key-2.jpg" height="300">

3. Flip the top case to control the position

    <img alt="Key Rotary top" src="img/parts-key-3.jpg" height="300">

4. Add the key to test it

    <img alt="Key top" src="img/parts-key-4.jpg" height="300">

## Display speed button

The display button allow to switch between manual/slow/fast mode of the bar or
7-segments displays. It is made with two parts: one to match the electronic switch,
the other part for handling.

1. Get intermediate part

    <img alt="Display speed position" src="img/parts-speed-1.jpg" height="300">

2. Position the intermediate part and flip the top case

    <img alt="Display speed top" src="img/parts-speed-2.jpg" height="300">

3. Put "top" part above intermediate part
    - You can add some liquid glue if the parts are not matching perfectly

    <img alt="Display speed assembled" src="img/parts-speed-3.jpg" height="300">

Note 1: Be careful, there is an orientation on the intermediate part and also on the
top part. Rotate the electronic switch to the left (there is an arrow on it).

Note 2: It could be easier to put intermediate part directly on electronic switch,
and at the end finish with the top part when everything is assembled (avoid wrong
orientation).

## Display selector, display manual, push and wire buttons

1. Prepare push and wire buttons are assembled with springs to force the up
   position:
    - Get the 5 mm long springs
2. Prepare display manual button is assembled too with springs to force the up
   position:
    - Get the 10 mm long springs
3. Put the display selector directly on the PCB

    <img alt="PCB with button" src="img/parts-pcb-2.jpg" height="300">

4. Put the manual, push and wire buttons in the top case
    - It is easier to put these parts on the top case instead of PCB side due to
    the springs

    <img alt="Push and wire" src="img/parts-top-assembled.jpg" height="300">

## Strings

To attach the key and the plug for the buttons, a hole is available on the left
to put strings. You can add liquid glue to ensure nothing is removed if pulled.

<img alt="String lock" src="img/parts-string.jpg" height="300">

## Closing

Once all the parts are in place, you can add the PCB and assemble the top and
bottom case.

1. Get the assembled top case

    <img alt="Top assembled" src="img/parts-top-assembled.jpg" height="300">

2. Add PCB, be careful to display speed button to be in the right orientation.
Do not forget the power button, close to the USB connector.

    <img alt="Top with PCB" src="img/parts-top-pcb.jpg" height="300">

3. Add bottom case with screw

    <img alt="Top with Bottom" src="img/parts-bottom.jpg" height="300">

Note 1: Gently turn the RGB buttons so that the intermediate parts match with the
PCB components. There is no mechanical stop on the casing, only done by the
electronic parts.

Note 2: You can adjust the bottom case holes with a 2.5 mm drill bit. If the
screws are difficult to insert, use a 2 mm drill bit on top case holes, be careful
to not use a drill bit too large.

## Finished

OFF | ON
:--:|:--:
<img src="img/parts-end-off.jpg" alt="Busy Board" height="400" /> | <img src="img/parts-end-on.jpg" alt="Busy Board" height="400" />
