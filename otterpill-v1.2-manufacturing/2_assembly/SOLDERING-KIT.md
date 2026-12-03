# Tools and consumables for hand assembly

| Item | Why |
|---|---|
| Top-side **stencil** (order with the PCBs from Robu) | Applies paste evenly to the FUSB302, STM32 and USB-C pads |
| **Solder paste** (lead-free SAC305 or Sn63/Pb37, type 4) | For stencil printing |
| **Hot-air rework station** (or hot plate) | Reflows the WQFN-14, LQFP-48 and USB-C connector |
| Fine-tip soldering iron (temperature-controlled) | Touch-ups, LEDs, headers |
| **No-clean flux** (gel/paste) | Essential for fine-pitch parts |
| Solder wick (desoldering braid) | Removing bridges between pins |
| Fine ESD-safe **tweezers** | Placing 0402 parts |
| **Magnifier / USB microscope** (10x or more) | Checking joints and bridges |
| Isopropyl alcohol (99%) + brush | Cleaning flux |
| Multimeter | Checking 3.3 V and shorts before power-up |
| USB-C cable + **5 V-only** USB charger | Safe first power-up |
| USB-C PD charger (20 V) | Testing USB Power Delivery later |
| ST-Link V2 (optional) | Debugging over SWD if USB DFU fails |

## Assembly order

1. Apply paste through the stencil.
2. Place all SMD parts (smallest first: 0402 passives, then ICs, USB-C last).
3. Reflow with hot air or a hot plate.
4. Inspect under magnification and fix bridges with flux + wick.
5. Before power-up: measure resistance between VBUS-GND and 3V3-GND (must not be ~0 Ω).
6. Power from a 5 V-only USB source and measure 3.3 V.
7. Hold the button while plugging in: the PC should show "STM32 BOOTLOADER".
