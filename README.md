# Wearable ECG Signal Acquisition Device

An Altium Designer hardware project for a wearable, single-channel electrocardiogram (ECG) prototype developed as a university engineering assignment. The design conditions the signal from skin electrodes, digitizes it with an external ADC, and provides an ESP32-H2 module for reading the samples.

## Hardware overview

```mermaid
flowchart TB
    subgraph Signal["ECG signal path"]
        direction LR
        Electrodes["ECG electrodes"] --> AFE["AD8233<br/>Amplification and filtering"]
        AFE -->|Analog ECG| ADC["ADS1220<br/>24-bit ADC"]
        ADC -->|SPI| MCU["ESP32-H2<br/>Microcontroller"]
    end

    subgraph Power["Power supply"]
        direction LR
        Input["Power input"] --> BuckBoost["TPS63070<br/>Buck-boost converter"]
        BuckBoost -->|3.9 V| Analog["3.3 V analog rail<br/>3V3A"]
        BuckBoost -->|3.9 V| Digital["3.3 V digital rail<br/>3V3D"]
    end
```

```text
ECG electrodes → AD8233 analog front end → ADS1220 ADC → SPI → ESP32-H2
```

| Block | Component | Function |
| --- | --- | --- |
| ECG analog front end | AD8233 | Amplifies and filters the electrode signal before digitization |
| Data conversion | ADS1220 | Digitizes the conditioned signal using a 24-bit delta-sigma ADC |
| Microcontroller | ESP32-H2-MINI-1-H2 | Interfaces with the ADC over SPI and provides hardware support for Bluetooth Low Energy |
| Power supply | TPS63070, TPS7A20, and TLV757P | Uses a 3.9 V buck-boost rail and separate 3.3 V rails for the analog and digital circuitry |
| PCB | Four-layer board | Integrates the signal acquisition, microcontroller, and power circuitry |

## Repository files

| File | Contents |
| --- | --- |
| [`ECG_Signal_Acquisition_Device.PrjPcb`](ECG_Signal_Acquisition_Device.PrjPcb) | Main Altium Designer project |
| [`ECG_Signal.SchDoc`](ECG_Signal.SchDoc) | ECG front end, ADC, and microcontroller schematic |
| [`ECG_PCB_Power.SchDoc`](ECG_PCB_Power.SchDoc) | Power supply schematic |
| [`ECG_PCB.PcbDoc`](ECG_PCB.PcbDoc) | PCB layout |
| [`ECG_PCB.SchLib`](ECG_PCB.SchLib) and [`ECG_PCB.PcbLib`](ECG_PCB.PcbLib) | Schematic symbols and PCB footprints |
| [`BOM.xlsx`](Project%20Outputs%20for%20ECG_Signal_Acquisition_Device/BOM.xlsx) | Bill of materials |
| [`ECG_PCB_rules.PDF`](ECG_PCB_rules.PDF) | PCB design-rule settings |
| [Design Rule Check report](Project%20Outputs%20for%20ECG_Signal_Acquisition_Device/Design%20Rule%20Check%20-%20ECG_PCB.html) | Exported Altium DRC results |

## Open the project

1. Clone the repository or download it as a ZIP from GitHub.

   ```bash
   git clone https://github.com/DulanaPiti/ECG_assignment.git
   ```

2. Open `ECG_Signal_Acquisition_Device.PrjPcb` in Altium Designer.
3. Review the signal and power schematics, then open `ECG_PCB.PcbDoc` to inspect the board layout.

## Project status

The included Altium DRC report records **zero violations** for the rules checked in that run. This repository contains the hardware design and its Altium outputs. Microcontroller firmware, Bluetooth streaming software, and measured ECG waveforms are outside the current repository scope.
