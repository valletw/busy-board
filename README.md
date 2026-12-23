# Busy Board

My son wanted a busy board and I took the challenge to do my own, fully managed
by hardware (no MCU, no software).

Here is a fully hardware managed busy board with buttons & LEDs and an incremental
counter displayed on 7-segments display or LEDs track. Counter increment speed
can be switched with rotary switch from manual (button) to 4 Hz. To avoid buying
coin cells, I added a Lithium battery charger with an USB-C port: charge power
can be set with a DIP switch.

Assembled | PCBA
:--------:|:----:
<img src="img/parts-end-on.jpg" alt="Busy Board" height="500" /> | <img src="img/board-v1.1.0.jpg" alt="Busy Board" height="500" />

## Hardware

Power:

- USB-C Lipo battery charger (check EEMB 3.7V battery)
- Power switch to completely cut the power supply
- Polarity check
- LED are powered with 3.3V (LDO) or 5V (Boost regulator) from battery

Note: Depending of the battery you bought, you can switch the orientation of the
connector to match with connector polarity of the battery.

Frequencies (improve battery consumption):

- An RC oscillator generate a 512 Hz frequency
- A binary counter generate multiple sub-frequencies from the 512 Hz
- A saw signal is generate from 128 Hz to generate LED PWM
- PWM duty cycle can be adjusted with potentiometer

Switches:

- 6 push switches that control 6 LEDs: Red, Orange, Green, White, Blue and Purple
- 3 rotary switch to control Red, Green, Blue LED power (change PWM duty cycle)
- Counter selector to switch between: 7-segments, LED track or unique LED
- Rotary switch to select counter speed: Button, 0.5 Hz, 1 Hz, 2 Hz or 4 Hz.

Note: All switches are similar but mechanical part will be 3D printed to provide
multiple type of switches: Push, Rocker, Toggle, Rotary, Key, Wire.

![Board top render](img/render-top.jpg)
![Board bottom render](img/render-bottom.jpg)

### Manufacturing

The board is manufactured by [JLCPCB](https://jlcpcb.com), here is the details
you will require to generate an order.

*Note: JLCPCB requests some modifications on output files, do not use direct
export from KiCad (check the FAQ)*

#### PCB

Files: [Gerbers](jlcpcb/gerbers.zip)

Configuration              | Value
---------------------------|---------------------------------
Base Materiel              | FR-4
Layers                     | 4
Dimensions                 | 140 x 180 mm
Different design           | 1
Delivery format            | Single PCB
PCB thickness              | 1.0 mm
PCB color                  | Green (other colors have fees)
Silkscreen                 | White
Materiel type              | FR4 TG135
Surface finish             | LeadFree HASL
Specify stackup            | No requirement
Via covering               | Plugged
Min via hole size/diameter | 0.3mm/0.45mm

*Note: All options have not been detail here, keep default value.*

#### Assembly

The project use 54 references with 26 extended. Extended parts bring extra cost
during assembly, around ~3$ per reference (no matter the number of components to
solder). To reduce the cost for small batch I propose two assembly configuration:

- Full: All managed by JLCPCB
- Partial: Basic parts and few extended parts are assembled per JLCPCB, and
  remaining parts can be buy on LCSC and soldered manually. Caution: do not forget
  to take into account custom fees depending of your country.

Files:

- [BOM Full](jlcpcb/bom-full.csv)
- [BOM Partial](jlcpcb/bom-partial.csv) - [BOM Extended](jlcpcb/bom-extended.csv)
- [CPL](jlcpcb/cpl.csv)

Configuration           | Value
------------------------|--------------------
PCBA type               | Economic
Assembly side           | Top
Tooling holes           | Added by JLCPCB
Confirm Parts Placement | Yes

Verify "pick & place" orientations and positions on the web viewer

*Note: All options have not been detail here, keep default value.*

## Mechanical

Mechanical parts are designed with Onshape platform:
[Busy Board](https://cad.onshape.com/documents/4bebf551e7c9856f660f0217/w/9f7780a03556069ed0d96ea6/e/af1ba3ff84993d90901075cf)

Here are the parts required to assemble the busy board:

- Case: [Top](mechanical/case-top.stl) & [Bottom](mechanical/case-bottom.stl)
- LEDs:
  - Mono color: [Guide](mechanical/led-guide-mono.stl) & [Reflector](mechanical/led-guide-mono-reflect.stl)
  - RGB colors: [Guide](mechanical/led-guide-rgb.stl) & [Reflector](mechanical/led-guide-rgb-reflect.stl)
  - Bar: [Guide](mechanical/led-guide-bar.stl) & [Reflector](mechanical/led-guide-bar-reflect.stl)
  - 7-segments: [Guide](mechanical/led-guide-segment.stl) & [Reflector](mechanical/led-guide-segment-reflect.stl)
- Buttons:
  - [Power](mechanical/button-power.stl)
  - Key: [Barrel](mechanical/button-key-barrel.stl) & [Key](mechanical/button-key-key.stl)
  - [Rocker](mechanical/button-rocker.stl) & [Lock](mechanical/button-lock.stl)
  - [Toggle](mechanical/button-toggle.stl) & [Lock](mechanical/button-lock.stl)
  - [Wire](mechanical/button-wire.stl) & [Plug](mechanical/button-wire-plug.stl)
  - [Push](mechanical/button-push.stl)
  - [Rotary](mechanical/button-rotary.stl)
  - [Display selector](mechanical/button-select.stl)
  - Display speed: [Intermediate](mechanical/button-speed.stl) & [Top](mechanical/button-speed-top.stl)
  - [Display manual](mechanical/button-counter.stl)
  - RGB: [Intermediate](mechanical/button-rgb.stl) & [Top](mechanical/button-rgb-top.stl)

All parts can be printed with 3D printer: I printed them with a Bambu Lab P2S
(no AMS required).

Here are the filaments used:

- Bambu Lab PLA Basic: White Jade (10100), Red (10200), Mistletoe Green (10502), Cyan (10603)
- Bambu Lab PLA Pure: Apricot (17300), Baby Blue (17600)
- Bambu Lab PETG Transparent: Transparent (32101)

And the printer plates used:

- Bambu Engineering Plate: for case top & bottom, and some buttons
- Bambu Textured PEI Plate: for all others parts

You can use 0.4 mm nozzle for almost all the parts, except the smaller ones that
require 0.2 mm nozzle:

- Power button
- RGB button, intermediate part
- Display speed button, intermediate part
- Locks for rocker and toggle buttons

Print profiles can be found on MakerWorld here:
[Print profiles](https://makerworld.com/fr/models/3894922-busy-board)

Assembly steps will be detailed in the following documents: [Assembly Guide](ASSEMBLY.md).
