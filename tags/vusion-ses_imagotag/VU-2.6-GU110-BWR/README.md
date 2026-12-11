---
permalink: /tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/
redirect_from:
  - /tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/README.html
title: "SES-imagotag / Vusion 2.6 GU110 — SE2266JS0C5"
description: "SES-imagotag / Vusion 2.6 GU110 e-paper ESL tag, panel SE2266JS0C5. Photos, markings, and flex references."
---

# VU-2.6-GU110-BWR

SES-imagotag / **Vusion** 2.6" class tag (Pervasive panel).

![Front](pictures/VU-2.6-GU110-BWR-black-front-01.webp)

## Identity

|         |                                                                             |
| ------- | --------------------------------------------------------------------------- |
| Brand   | SES-imagotag / Vusion                                                       |
| Name    | 2.6 GU110                                                                   |
| Housing | gray                                                                        |
| Panel   | [SE2266JS0C5](/My-e-Paper-Wiki/screens/266/BWR/SE2266JS0C5/), BWR, 296×152 |

Details in [doc/references.md](doc/references.html).

## Panel

Pervasive **SE2266JS0C5** sticker on the panel back. Native **152×296**, `setRotation(3)` → **296×152**. Driver `GxEPD2_266c_SE2266JS0C5` (vendor Pervasive GxEPD2 fork).

## Reuse

```cpp
#include <GxEPD2_3C.h>

GxEPD2_3C<GxEPD2_266c_SE2266JS0C5, GxEPD2_266c_SE2266JS0C5::HEIGHT> display(
    GxEPD2_266c_SE2266JS0C5(/*CS*/ 5, /*DC*/ 17, /*RST*/ 16, /*BUSY*/ 4));

void setup() {
  display.init(115200);
  display.setRotation(3);
  display.setFullWindow();
  display.firstPage();
  do {
    display.fillScreen(GxEPD_WHITE);
  } while (display.nextPage());
}
```

See [code/panel.ino](code/panel.ino).

## References from photos

| Photo                                                                                | Extracted references                                                                                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![VU-2.6-GU110-BWR-gray-pcb-01.webp](pictures/VU-2.6-GU110-BWR-gray-pcb-01.webp)       | `222303-07` (PCB silkscreen / revision); `imagotag` (Brand or vendor name); `RFRTx024G` (PCB silkscreen / revision)                                           |
| ![VU-2.6-GU110-BWR-gray-pinout-02.webp](pictures/VU-2.6-GU110-BWR-gray-pinout-02.webp) | `2325` (Date code / lot); `A1360061-00 01` (Flex / FPC part number)                                                                                           |
| ![VU-2.6-GU110-BWR-gray-screen-01.webp](pictures/VU-2.6-GU110-BWR-gray-screen-01.webp) | `24116-00626` (Panel module / glass ID); `B00D78211J` (Panel module / glass ID); `SE2266JS0C5` (Panel module / glass ID); `SPP1ZV1` (Panel module / glass ID) |

## Photos

### Front

![VU 2.6 GU110 BWR black front 01](pictures/VU-2.6-GU110-BWR-black-front-01.webp)

### Open

![VU 2.6 GU110 BWR black open 01](pictures/VU-2.6-GU110-BWR-black-open-01.webp)

![VU 2.6 GU110 BWR gray open 01](pictures/VU-2.6-GU110-BWR-gray-open-01.webp)

![VU 2.6 GU110 BWR gray open 02](pictures/VU-2.6-GU110-BWR-gray-open-02.webp)

### Battery

![VU 2.6 GU110 BWR black battery 01](pictures/VU-2.6-GU110-BWR-black-battery-01.webp)

### PCB

![VU 2.6 GU110 BWR gray pcb 01](pictures/VU-2.6-GU110-BWR-gray-pcb-01.webp)

### Pinout

![VU 2.6 GU110 BWR gray pinout 01](pictures/VU-2.6-GU110-BWR-gray-pinout-01.webp)

![VU 2.6 GU110 BWR gray pinout 02](pictures/VU-2.6-GU110-BWR-gray-pinout-02.webp)

### Screen

![VU 2.6 GU110 BWR gray screen 01](pictures/VU-2.6-GU110-BWR-gray-screen-01.webp)

![VU 2.6 GU110 BWR gray screen 02](pictures/VU-2.6-GU110-BWR-gray-screen-02.webp)

![VU 2.6 GU110 BWR gray screen 03](pictures/VU-2.6-GU110-BWR-gray-screen-03.webp)
