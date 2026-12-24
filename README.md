# LM317 Adjustable Power Supply

My first PCB project, from my first year of electronics and communication engineering at Kocaeli University (spring 2025). It was a homework project: a small adjustable DC power supply. I designed the board in Altium Designer, then made it at home with an iron, an etching bath and a mini drill.

![The finished board and the transformer in the box](images/5_in_the_box.jpg)

## How it works

1. A transformer (2 × 12 V, 15 VA) lowers the mains voltage.
2. Four 1N4007 diodes turn the AC into pulsing DC.
3. C1 (2200 µF) smooths it.
4. An LM317T regulator keeps the output steady.
5. Turning the 5 kΩ potentiometer changes the output voltage.

![Schematic](images/schematic.png)

The output is set by R1 (240 Ω) and the potentiometer:

`Vout ≈ 1.25 V × (1 + RV1 / R1)`

The lowest setting is about 1.25 V. The highest is limited by the voltage coming from the transformer.

## Parts

| Part | Value |
|---|---|
| Regulator | LM317T |
| D1–D4 | 1N4007 |
| C1 | 2200 µF |
| C2 | 0.33 µF |
| C3 | 100 µF |
| R1 | 240 Ω |
| RV1 | 5 kΩ potentiometer |
| J1, J2 | 2-pin terminal blocks |
| Transformer | 2 × 12 V, 15 VA |
| Board | 5 × 10 cm, single-sided copper |

## The board

| Layout | 3D view |
|---|---|
| ![PCB layout](images/pcb_layout.png) | ![3D view](images/pcb_3d.png) |

## Making it at home

| | |
|---|---|
| ![Toner transfer](images/1_toner_transfer.jpg) | **1. Transfer.** I laser-printed the layout and ironed it onto the copper. The toner sticks and protects the tracks. |
| ![Etching](images/2_etching.jpg) | **2. Etching.** The bath removes the copper that is not covered by toner. |
| ![Etched and drilled board](images/3_etched_and_drilled.jpg) | **3. Drilling.** I cleaned off the toner and drilled the holes. |
| ![Soldered board](images/4_soldered.jpg) | **4. Soldering.** I checked the tracks with a multimeter, then soldered the parts. |

## What went wrong

It did not work the first time. I had to make the board several times.

- **Ironing:** the iron did not press evenly, so some of the toner did not stick to the copper.
- **Etching:** sometimes the acid did not remove enough copper, and sometimes it removed too much.
- **Broken tracks:** on my first try the tracks broke, so I printed the layout and started again.
- **Drilling:** this was the hardest part for me.

## Safety

- One side of the transformer is at mains voltage. Mains wiring needs a closed, insulated box and a fuse.
- I etched with hydrochloric acid and hydrogen peroxide. This mixture gives off toxic chlorine gas, so I do not recommend it for home use.

## What I learned

This was a while ago and I did not take notes, so I only remember the general picture. I went through every step of making a board once: schematic, layout, etching, drilling and soldering. I also saw that a design that looks fine on the screen can still fail when you make it by hand, and that trying again is part of the work.

## What I would do differently now

- Measure the output range, the ripple and the voltage under load, and write the results down. I have no measurements from this project, and the circuit is no longer assembled.
- Add a fuse and keep the mains wiring short and fully covered.
- Use wider tracks and a ground area.

My later project, the Source Follower Gain Meter, has a factory-made two-layer board, an FPGA and measured results.

## About

Made by Mehmet Elbaşı. It's a little amateur, but it was my first one :)
