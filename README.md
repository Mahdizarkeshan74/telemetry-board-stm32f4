# Telemetrie-Platine mit STM32F411

Hardware-Projekt: Schaltplan und Leiterplatte (Altium Designer) für ein Messdaten-Erfassungsmodul auf Basis eines STM32F411. Die runde Platine nimmt analoge und digitale Signale, Beschleunigungssensoren und eine GPS-Schnittstelle auf und stellt Datenschnittstellen für ein Telemetriesystem bereit.

| Oberseite (3D) | Unterseite (3D) |
|---|---|
| ![Oberseite](images/3D_Oberseite.png) | ![Unterseite](images/3D_Unterseite.png) |

## Mein Anteil

Ich habe den **Schaltplan und das Platinenlayout in Altium Designer** erstellt. Die Firmware gehört nicht zu diesem Projekt und ist nicht Teil dieses Repositorys. Hier liegt nur die Hardware.

## Überblick

| Bereich | Umsetzung |
|---|---|
| Mikrocontroller | STM32F411VET6 (ARM Cortex-M4, 100-Pin-LQFP), Quarz, SWD-Anschluss, BOOT0 |
| Analogeingänge | 12 Kanäle mit Spannungsteilern und Operationsverstärkern (4 × LM124), zusätzlich 4 Kanäle über den externen 16-Bit-ADC ADS1115 (I²C) |
| Digitaleingänge | 16 Anschlüsse (D1–D16), Anpassung über Widerstandsarrays und 74HC245-Bustreiber, getrennte Eingänge für GPS-Signale |
| Beschleunigungssensoren | 2 × ADXL345 und 1 × ADXL375 (höherer Messbereich), jeweils über eine eigene SPI-Schnittstelle mit Chip-Select und Interrupt-Leitungen |
| Schnittstellen | RS-232 (MAX3221) und RS-422 (MAX3490), Anschlüsse für Telemetrie und GPS |
| Spannungsversorgung | Batterie- und 12-V-Eingang, DC/DC-Wandler TMR 1-1213 für die ±12-V-Versorgung, Linearregler für 9 V, 5 V und 3,3 V (LF33, TPS76950, TPS76933), getrennte analoge und digitale Versorgung und Masse, Ferritperlen |
| Platine | rund, zweilagig, SMD-Bauteile (überwiegend 0603), 4 Befestigungsbohrungen, Randanschlüsse für Ein- und Ausgänge |

Die Angaben stammen aus Schaltplan, Layout und Stückliste in diesem Repository.

## Schaltplan

Der Schaltplan ist in Funktionsblöcke gegliedert: Power, Analog part, Digital part, Accelerometer, MAX3221, MAX3490, ADC, Micro, LED und Anschlüsse.

![Schaltplan](images/Schaltplan.png)

Als PDF mit Layout-Ansicht und Lagenaufbau: [docs/Tele_Schaltplan_Layout_Lagenaufbau.pdf](docs/Tele_Schaltplan_Layout_Lagenaufbau.pdf)

## Inhalt des Repositorys

| Pfad | Inhalt |
|---|---|
| `hardware/` | Altium-Projekt: `Tele.PrjPcb`, `Tele.SchDoc`, `Tele.PcbDoc` |
| `docs/` | Schaltplan, Layout und Lagenaufbau als PDF, Stückliste (BOM) als Excel |
| `images/` | 3D-Ansichten der Platine, Schaltplan als Bild |

## Werkzeuge

Altium Designer (Schaltplan, PCB-Layout, 3D-Ansicht, Stückliste).
