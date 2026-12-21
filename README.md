
# AltiLogger
### Custom Altitude and GPS Tracking Logger

AltiLogger is a custom PCB designed for altitude measurement,
motion sensing and GPS-based track logging.

The project is based on the TTGO T7 (v1.4), CJMCU-117
10DOF sensor module (MS5611 + MPU-9250), ATGM336H
GPS/BeiDou module and an SD card interface.

## Playable link

▶️ [Watch Demo Video](https://youtu.be/FizveutyCNM)

## Lapse Link

▶️ [Hack Club Lapse Timelapse](https://lapse.hackclub.com/timelapse/nM5EtxnjnWjk)

## Project

### 3D PCB Representation

![AltiLogger 3D PCB](image/3d.png)

### PCB Layout and Routing

![AltiLogger PCB Routing](image/routing.png)

### Circuit Schematic

![AltiLogger Schematic](image/sem.png)

## Repository Structure

| Folder/File | Description |
|---|---|
| BOM file/ | Bill of Materials |
| Gerber File/ | PCB manufacturing files |
| OBJ File/ | 3D PCB model files |
| Semantic File/ | Circuit schematic file |
| Sourse File/ | PCB design source files |
| image/ | Project images |
| PCB_AltiLogger.pcbdoc | PCB design document |
| PickAndPlace File.csv | Component placement data |
| README.md | Project documentation |

## PCB Design Files

The PCB design document is stored in:

`PCB_AltiLogger.pcbdoc`

The source design files are available in:

`Sourse File/sourse file.json`

`Sourse File/sourse file.svg`

The circuit schematic is available in:

`Semantic File/semantic file.schdoc`

The Gerber files for PCB fabrication are stored in:

`Gerber File/Gerber File.zip`

The 3D PCB model files are available in:

`OBJ File/OBJ or STEP File.zip`

The repository also includes the Bill of Materials
and Pick and Place files.

## Bill of Materials (BOM)

The following table contains the components listed
in the exported PCB Bill of Materials.

| Component | Designator | Quantity | Unit Price (USD) |
|---|---|---:|---:|
| U.FL-R-SMT-1(10) | ANT | 1 | $0.209 |
| 10nF | C1 | 1 | TBD |
| 100nF | C2 | 1 | TBD |
| 473521001 | CARD1 | 1 | $1.032 |
| Header Male 1x1 | GND1,J5,VBAT | 3 | $0.012 |
| Header Male 1x2 | HP | 1 | $0.028 |
| Z-211-0611-0021-001 | J1 | 1 | $0.044 |
| Header Male 1x4 | J2,J6 | 2 | $0.051 |
| 77311-102-03LF | J3,J4 | 2 | $0.237 |
| K2-1107ST-A4SW-06 | KEY1,KEY2 | 2 | $0.075 |
| 47nH | L1 | 1 | TBD |
| 270Ω | R1 | 1 | $0.007 |
| 33kΩ | R7 | 1 | TBD |
| 10kΩ | R8 | 1 | TBD |
| 10kΩ | R2,R3,R4,R5,R6 | 5 | $0.072 |
| 100Ω | R9 | 1 | $0.031 |
| ATGM336H-5N31 | U2 | 1 | $3.261 |

**Available Component Subtotal: $5.734 USD**

## Design File Usage

### 1. Download the Project

The complete repository can be downloaded as a ZIP file.

### 2. View the Design

The PCB source files can be inspected using
compatible PCB design software.

- [EasyEDA](https://easyeda.com/)
- [Altium Designer](https://www.altium.com/)

The repository also includes schematic images,
PCB routing images and 3D model files.

### 3. Manufacturing Documentation

Gerber files, BOM and Pick and Place data are
included for manufacturing review and quotation.
