# Hand Exoskeleton Controller

A desktop enclosure and electronics layout for a hand exoskeleton controller. The design accommodates an **STM32F103** control board, a separate power board, and an **ILI9488** colour display.

![Assembled enclosure with the display and front-panel controls](media/enclosure.png)

## Inside the enclosure

| PCB layout | Cover removed |
| --- | --- |
| ![Control and power board mock-ups inside the base](media/pcb-layout.png) | ![Exploded view showing the cover, screws, and boards](media/exploded-view.png) |

## Design

- Enclosure dimensions are **104 × 122.27 × 70 mm** (W × D × H), with an **87 × 55 mm** display opening.
- The front panel has two buttons and a rotary control. Four screws and two side clips secure the removable cover.
- The layout reserves **72 × 52 mm** for the control board and **72 × 30 mm** for the power board. These are provisional dimensions for the fit study.

## Electronics overview

The reference schematic describes a controller that reads finger-flex sensors and electromyography (EMG) signals and controls the exoskeleton's DC motors. The electronics are split between a control board and a power board.

| Circuit block | Main components and role |
| --- | --- |
| Control and sensing | **STM32F103** microcontroller, finger-flex sensor inputs, and an **LM324** analogue front end for the EMG inputs. |
| Motor drive | **DRV8833** and **DRV8837** drivers for the exoskeleton's DC motors. |
| User interface | **3.5-inch ILI9488 TFT** display over SPI, two push buttons, and a rotary encoder. |
| Power | Separate power board with a **12 V input** and **LM7805** and **LM317** linear regulators. |

This overview summarises the reference schematic. The repository contains the mechanical layout. The electrical schematic, PCB routing, and complete bill of materials remain part of the electronics design work.

## Project files

| File | Contents |
| --- | --- |
| [SOLIDWORKS assembly](cad/Exoskeleton-Controller.SLDASM) | Enclosure, boards, display, and hardware. All referenced parts are in `cad/`. |
| [Editable drawing](cad/Exoskeleton-Controller.SLDDRW) · [A3 PDF](docs/enclosure-drawing-en.pdf) | Dimensioned enclosure drawing and cover removal instructions. |
| [PCB layout](media/pcb-layout.png) · [Exploded view](media/exploded-view.png) | Internal placement of the boards and mounting hardware. |
| [Cover removal video](media/cover-removal.mp4) | Shows how to remove the screws, release the clips, and lift the cover. |

## Viewing the assembly

Open `cad/Exoskeleton-Controller.SLDASM` in SOLIDWORKS 2025. Select the **PCB layout - open housing** display state to see the boards. To play the removal sequence, expand the configuration in ConfigurationManager, right-click the exploded view, and select **Animate Explode**.

## Project status

The closed assembly passed the SOLIDWORKS interference check. The boards and components are mechanical mock-ups. PCB fabrication requires the actual board outlines, mounting dimensions, and routed board files. Component fit and clip operation still need physical testing.

The CAD files were saved in SOLIDWORKS Student Edition and carry educational markings. The exported PDF also displays the educational notice.
