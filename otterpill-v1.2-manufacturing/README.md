# OtterPill v1.2: manufacturing package

Ready-to-order files for the **OtterPill v1.2** STM32F072 + USB-C PD dev board
(43.2 x 17.6 mm, 2 layers). v1.2 is the only revision the designer marks as
"tested and works".

Original design by Jana Marie Hemsing: **https://github.com/Jana-Marie/OtterPill**
(licensed CERN-OHL-S v2, see `LICENSE.md`).

## Folder contents

```
1_pcb_order/
  OtterPill-gerber-v1.2.zip        <- upload this to the PCB maker (e.g. Robu.in)
  ORDER-SPECS.md                   <- settings to choose on the order form
2_assembly/
  OtterPill-BOM.csv                <- corrected BOM (values match the PCB)
  OtterPill-pick-and-place-top.csv <- component positions, top side only
  OtterPill-schematic.pdf          <- schematic, for checking parts and polarity
  shopping-list.csv                <- parts to buy for 1 / 5 / 10 boards
  procurement-BOM.csv              <- purchase list with part numbers and India sources
  SOLDERING-KIT.md                 <- tools needed for hand assembly
pinout.png                         <- pin diagram
LICENSE.md                         <- CERN-OHL-S v2
```

## Ordering bare PCBs

Send only `1_pcb_order/OtterPill-gerber-v1.2.zip` and pick the options in
`ORDER-SPECS.md`. Order a **top-side stencil** with it.

## Ordering assembled boards

Send the Gerber zip, plus `OtterPill-BOM.csv` and `OtterPill-pick-and-place-top.csv`.
Ask the assembler to check part **rotation** in their preview (KiCad exports
often show the LQFP-48, SOT-23-6 and USB-C rotated), and to leave **R1 and R2 empty**.

## BOM correction (important)

The upstream `HW v1.2/OtterPill.csv` lists **R6 = 10k, R7 = 3k3, R12 = 10k**.
These do not match the PCB. R6/R7 set the SY8201 regulator output
(Vout = 0.6 V x (1 + R6/R7)):

| BOM | R6 / R7 | Output |
|---|---|---|
| Upstream `OtterPill.csv` (wrong) | 10k / 3k3 | ~2.4 V |
| This package (= PCB and `production/OtterPillBOM.csv`) | 100k / 22.1k | **3.31 V** |

This package uses the corrected values from the designer's own
`production/OtterPillBOM.csv` ("fixed 100k" commit).

The MCU is listed as STM32F072**CB**T6 (128 KB). STM32F072**C8**T6 (64 KB) is the
same package and works too.

## First power-up checks

1. Inspect the board under magnification for bridges on U2 (LQFP-48), U4 (WQFN-14) and J1 (USB-C).
2. Power from a **5 V-only** USB source first and measure **3.3 V** on the +3V3 pin.
3. Hold the button while plugging in. The board should enumerate as **"STM32 BOOTLOADER"** (DFU).
4. Flash the Blink example (LED on PB13):
   `dfu-util -a 0 -s 0x08000000:leave -D Blink.bin`
5. Only then test USB-PD (up to 20 V) with a PD charger and
   https://github.com/Jana-Marie/USB-PD-Firmware.

## License obligations if you sell boards

CERN-OHL-S v2: keep the source location
(`https://github.com/Jana-Marie/OtterPill`) visible on the board or packaging,
and publish any modified design files under the same license. The license does
not cover the "OtterPill" name, so selling under your own name is safer.
