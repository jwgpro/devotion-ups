# Devotion project: 200W DC-DC UPS

Battery solution for the [Devotion laptop project](https://github.com/jwgpro/devotion-laptop).

> [!IMPORTANT]
> In progress.

Provisional specifications below. These are still subject to finalisation.

- Inputs: 12-24V 10A DC jack (5.5x2.5mm), 5-20V 5A USB-C
- Outputs: 12-24V 10A main output, 12V 6.5A PCI-E dGPU additional power, 5V 5A USB-C (for e.g. a Raspberry Pi). Not intended to be an outright ATX power supply
- Total rated output power 200W
- 6S BMS supporting Li-ion/NMC and LiFePO4/LFP chemistry 18650 cells; minimum 15A cell CDR
- USB HID communication for battery status reporting to a connected operating system (Windows, GNU/Linux)
- User-configurable options, like stop charge percentage (e.g. 80%) to optimise battery longevity

To safely handle the high currents involved, the 18650 cells will need to have spot-welded tabs, which then need to be soldered to the BMS. It's convenient to get pre-tabbed 18650 cells, so you only need to do the soldering.

![Provisional UPS layout](docs/ups-provisional.png)
![Provisional BMS location](docs/bms-provisional.png)

## Power budgeting

We'll use the _[OpenUPS2](https://github.com/jwgpro/devotion-ups#openups2)_ as an example for this subject, as it's available right now.

Because system voltage can vary, constraints here are generally measured in current (**amps**, A) rather than power (watts, W), where _power = voltage \* current_.

> [!NOTE]
>
> <details>
> <summary>Basic electrical concepts (click to expand)</summary>
>
> Voltage (volts V): Like water pressure; higher is more dangerous
>
> Current (amps A): Like water flow rate; causes heat, need thicker cable
>
> Power (watts W = voltage \* current): Rate of energy consumption over time; lower is more efficient if the same work is done
>
> </details>

A UPS has a maximum output current. The OpenUPS2 can output up to 5A continuously (as opposed to in bursts, which might be higher). Combined with the output voltage you might set it to for a given motherboard, that's 60W @ 12V, 95W @ 19V, or 120W @ 24V. You have to fit your entire system in that power budget, whether on battery power or not, because the UPS is always between the power adapter and the sytem.

Selection of 18650 cells for the UPS must be done carefully. They have a maximum output current; a continuous discharge rating (CDR). Exceeding this can cause thermal runaway: **fire or explosion**. I specify a minimum safe cell CDR for `devotion-ups`, but the OpenUPS2 does not; a calculation for it is below.

> [!NOTE]
>
> The OpenUPS2 has 3 cells in series (3S), and the cell chemistry can be LiFePO4/LFP (3.2V per cell \* 3 = 9.6V) or Li-ion/NMC (3.6V per cell \* 3 = 10.8V). In the worst case, the OpenUPS2 may need to provide 120W from a LiFePO4 pack at low charge for a short time, as the pack voltage drops to 7.5V, which will draw 16A. Realistically the pack won't draw 16A for very long, but to be safe, you should go with a **20A cell CDR**. For a Li-ion pack, the minimum voltage would be around 8.1V, drawing up to 14.8A, but overprovisioning by ~20% is a good idea anyway.

Cells can be optimised for current (CDR) or capacity, not both. For example, up to 25A / 2500 mAh, or 10A / 3500 mAh, or somewhere inbetween. After you select a safe cell CDR, you can find whatever cell **from a reputable brand** provides more capacity. Beware of fake cells which advertise unrealistic figures, especially dangerous if they inflate the CDR.

Battery charging needs some power too. It depends on the UPS how much power is allocated for that. The OpenUPS2 says it charges at 3\*3.5V 1A (10.5W) for LiFePO4. Put together, a power adapter needs to provide the UPS enough power for the worst-case system load, plus the battery charging load, at the same time.

### Suggested 18650 cells

These are just common examples. You can easily find more up-to-date recommendations online. Li-ion cells are probably going to be much easier to find than LiFePO4.

> [!TIP]
>
> | Cell             | Chemistry  | CDR | Capacity |
> | ---------------- | ---------- | --- | -------- |
> | Sony/Murata VTC6 | Li-ion/NMC | 15A | 3000 mAh |
> | Samsung 25R      | Li-ion/NMC | 20A | 2500 mAh |

## Alternatives

### [OpenUPS2](https://www.mini-box.com/OpenUPS2)

- Input: 11-24V
- Programmable output: 12-24V 5A (60-120W)
- 3S BMS supporting Li-ion/NMC and LiFePO4/LFP chemistry 18650 cells

This only has a single output, e.g. to provide motherboard power. It doesn't expose anything for PCI-E dGPU additional power, though the max wattage is low enough that you probably couldn't make use of that anyway.

I wrote about my experiences using an OpenUPS2 in the spoilered section at the end of [this post](https://smallformfactor.net/forum/threads/itx-laptops-means-to-build-one.19810/post-290251).

Despite what the name may suggest, the OpenUPS2 is a proprietary device. Neither hardware nor firmware sources are available.

I don't see that they have documented the required CDR (continuous discharge rating) for the x3 18650 cells you need to bring here. 20A CDR cells should be safe up to 120W (24V 5A) regardless of chemistry (LiFePO4/LFP or Li-ion/NMC); see the calculation above in _[Power budgeting](#power-budgeting)_.

Ensure you use LiFePO4 cells with the LiFePO4 firmware (default), or Li-ion cells with the Li-ion firmware (needs flashing).

Cables you may need, some of which may come with the device:

- 4-pin ATX (P1 connector) to panel-mount DC jack, for input power
- 4-pin ATX (P2 connector) male-to-male, for output power
- Optional: 4-pin ATX extension (male-to-female)
- JST PH 3-pin (P6 connector) to 2-pin motherboard header (power button header), to send "power on" to the motherboard
- JST PH 5-pin (P3 connector) to 4-pin USB motherboard header, for monitoring and configuring the device
- JST PH 2-pin (P10 connector) to push button, to start/stop

### DIY

I wrote about my experiences doing this [in the SFF Network's Devotion project thread](https://smallformfactor.net/forum/threads/devotion-thin-itx-laptop.19135/post-284370). I didn't do it very competently, so you should take it as a warning rather than advice. You won't get anything out of this if you already know power electronics.

For OS-level battery reporting (i.e. you see the battery percentage in the system tray), there is [abratchik](https://github.com/abratchik)'s [Arduino-based USB HID-compliant UPS](https://projecthub.arduino.cc/abratchik/hid-compliant-ups-with-arduino-3e597a), which I tested as working.

## Licence

CERN-OHL-S-2.0
