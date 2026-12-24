# The solar charger
A solar charger controller is a device that regulates the charging and discharging of a battery connected to a solar panel. It protects the battery from overcharging, overdischarging, overvoltage, and reverse current. It also optimizes the power output of the solar panel and the battery life.

It is a device that can convert sunlight into electricity and charge your gadgets, such as phones, tablets, cameras, or laptops. Solar chargers are useful for outdoor activities, such as camping, hiking, or traveling, where you may not have access to a power outlet. Solar chargers can also help you save money and reduce your environmental impact by using renewable energy.

# The size
There are different types of solar chargers, depending on their size, power output, portability, and features. Some solar chargers are small and foldable, and can be attached to your backpack or tent. Others are larger and more powerful, and can be used to power multiple devices or even a solar generator. Some solar chargers have built-in batteries, while others need to be connected to an external power bank. Some solar chargers have USB ports, while others have DC outputs or adapters for different devices.

## Solar controller: peak-power 12V charger

### Purpose

A peak-power 12V solar charger for 3.7V batteries, inspired by Tim Nolan's Arduino design. In addition to charging, the design exposes battery voltage, solar voltage, solar current, and solar watts as CoAP resources — telemetry you could read over the network.

### Schematic

The schematic is `solar/solar.kicad_sch` (KiCad eeschema 20211123, A3 sheet, title "Peak Power Solar Charger", rev V2.0, dated 2020-04-25, author Ralf Schlatterbeck). Key elements to walk through: the solar input rail, the buck/boost charging path to the 3.7V battery, the current-sense arrangement for the four CoAP-measured quantities, and the microcontroller interface. [Not documented in repo: the specific part values and the MCU part number — the schematic symbol library references are generic (e.g. Device:C, Device:D_Schottky) with empty Footprint fields, so exact BOM part numbers would need to be reverse-engineered from the layout.]

### Layout

The board was never manufactured. I built it on a breadboard instead; the layout work exists as an Inkscape drawing (`layout.svg`, several layers) rather than a finished KiCad `.kicad_pcb`. That means there are no Gerbers, no pick-and-place files, and no first-article lessons from fab for this board — it's a design-on-paper-plus-breadboard project.

### Lesson learned

Design the telemetry (what you want to measure) before you freeze the schematic. Here the four CoAP measurements drove the current-sense topology, but because the board was never spun, I never validated whether the sense resistors and dividers actually gave usable accuracy. Next time I'd build a minimal measurable prototype before committing to the full schematic.