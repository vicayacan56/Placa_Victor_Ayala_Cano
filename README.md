# EEG acquisition and MIDI interface PCB

Custom two-layer PCB developed for my final degree project in Biomedical Engineering at the University of Málaga: **Design of a Brain-Computer Interface for the Sonification of Brainwaves**.

The board integrates a four-channel EEG acquisition front end based on the Texas Instruments ADS1299-4 with an Arduino UNO Q for data acquisition, processing and MIDI output. It was designed in KiCad, fabricated and assembled as part of the project.

## Hardware architecture

The circuit is divided into two electrically separated domains: an isolated biopotential acquisition front end and a non-isolated processing and communication section.

```mermaid
flowchart LR
    subgraph AFE[Isolated acquisition domain]
        IN[Input connector] --> PROT[Input protection and RC networks]
        PROT --> ADC[ADS1299-4: four-channel ADC]
        ADC --- BIAS[BIAS electrode interface]
        PS[Isolated power and regulation] --> ADC
        PS --> ISO2[Digital isolator: acquisition side]
        ADC <-->|SPI and control| ISO2
    end
    subgraph HOST[Processing and MIDI domain]
        PWR[5 V supply bus and battery input] --> MCU[Arduino UNO Q]
        MCU <-->|SPI and control| ISO1[Digital isolator: host side]
        MCU -->|UART TX| MIDI[Transistor MIDI output stage]
        MIDI --> DIN[5-pin DIN MIDI OUT]
    end
    ISO2 <-.-> ISO1
    PWR -.->|Isolated DC/DC| PS
```

### 1. EEG acquisition front end

- **ADS1299-4PAGR:** four differential input channels with 24-bit biopotential conversion.
- **Input interface:** a 2 × 11 header exposes the four differential channel pairs, reference/test connections, the BIAS output, GPIOs and supply connections.
- **Input conditioning:** 2.2 kΩ series resistor networks and 1 nF capacitor networks on the channel inputs, together with TPD4E1U06 protection arrays.
- **BIAS circuitry:** feedback and electrode interface connected to the ADS1299 BIAS amplifier.

### 2. Isolation and power supply

The board separates the front-end ground (`GNDD`) from the host ground (`GND`). The acquisition domain is powered through a Murata CRE1S0505SC isolated DC/DC converter, while the ADuM3151 transfers the SPI signals and the acquisition control lines across the digital isolation boundary.

| Supply rail | Implementation |
| --- | --- |
| Isolated 5 V | CRE1S0505SC DC/DC converter |
| 3.3 V | AMS1117-3.3 regulator for the digital acquisition circuitry |
| +2.5 V | MIC5504-2.5 regulator for the analog supply |
| −2.5 V | LM2664 voltage inverter followed by TPS72325 negative regulator |

A battery input is included on the non-isolated supply side. The design also incorporates supply decoupling and a power indicator.

### 3. Processing and MIDI output

The Arduino UNO Q interfaces with the ADS1299 through isolated SPI, including chip select, data-ready, start and reset signals. The firmware configures the ADC and handles acquisition and data transfer.

A UART-driven transistor output stage connects to a physical five-pin DIN MIDI OUT connector. This allows the wider BCI system to translate EEG-derived features into MIDI events for sound synthesis. The signal-processing and mapping functions are documented in the associated software repository rather than implemented by the PCB itself.

## PCB design

- **CAD:** KiCad 9.
- **Stack-up:** two copper layers, FR-4, nominal thickness of 1.6 mm.
- **Layout:** separate host and acquisition ground regions, including the isolated power and digital communication interfaces.
- **Assembly:** mixed surface-mount and through-hole components, board-to-board headers, and a DIN connector.
- **Documentation:** schematic, PCB layout, bill of materials, interactive BOM and selected STEP models.

## Repository contents

| File or directory | Description |
| --- | --- |
| [`Placa_Victor_Ayala_Cano.kicad_pro`](Placa_Victor_Ayala_Cano.kicad_pro) | KiCad project |
| [`Placa_Victor_Ayala_Cano.kicad_sch`](Placa_Victor_Ayala_Cano.kicad_sch) | Complete electrical schematic |
| [`Placa_Victor_Ayala_Cano.kicad_pcb`](Placa_Victor_Ayala_Cano.kicad_pcb) | PCB layout |
| [`Placa_Victor_Ayala_Cano.csv`](Placa_Victor_Ayala_Cano.csv) | Exported bill of materials |
| [`bom/ibom.html`](bom/ibom.html) | Interactive BOM (download and open locally in a browser) |
| [`3Dmodels/`](3Dmodels/) | STEP models for the Arduino UNO Q and DIN connector |

Open the project in KiCad 9 to inspect the schematic, layout and 3D view. The placed connector footprint is embedded in the PCB; the local custom `57PC5FS` footprint library referenced by the project is not included in this repository. Before a new build, review the current design files and regenerate the BOM and manufacturing outputs as needed.

## Related repositories

- [EEG-MIDI System](https://github.com/vicayacan56/EEG-MIDI-System_ads1299) — firmware, data transfer and real-time signal-processing architecture.
- [ADS1299Plus](https://github.com/vicayacan56/ADS1299-Library) — C++ library for register-level control and acquisition from the ADS1299 family. The library supports 4-, 6- and 8-channel variants; this PCB uses the four-channel device.

## Project status and safety

This is an academic research and prototyping project, not a medical device. The inclusion of isolation and protection circuitry does not establish compliance with medical electrical safety standards or suitability for connection to people. Patient-connected or human-subject use requires separate qualified safety assessment and appropriate approvals. No clinical certification or measured performance specifications are claimed here.

**Author:** Víctor Ayala Cano — University of Málaga.
