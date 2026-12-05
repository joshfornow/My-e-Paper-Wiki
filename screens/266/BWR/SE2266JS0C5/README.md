---
layout: default
title: "SE2266JS0C5 - 2.66 inch BWR E-Paper Display"
description: "Technical specifications, glass reference and hardware information for the SE2266JS0C5 2.66 inch Pervasive BWR e-paper display (296×152)."
permalink: /screens/266/BWR/SE2266JS0C5/
---

# SE2266JS0C5

![Panel](pictures/VU-2.6-GU110-BWR-gray-screen-01.webp)

Pervasive **2.66"** panel, **296×152** BWR (native 152×296, rotation 3).

## Notes

|                 |                                     |
| --------------- | ----------------------------------- |
| Sticker         | SE2266JS0C5 / SPP1ZV1 / 24116-00626 |
| Controller      | iTC SmallCJ                         |
| GxEPD2          | `GxEPD2_266c_SE2266JS0C5`           |
| Full refresh    | about 20 s                          |

## Code

Pervasive vendor GxEPD2 fork required.

## Extracted from retail tags

| Tag | Panel source |
| --- | --- |
| [![VU-2.6-GU110-BWR](../../../../tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/pictures/VU-2.6-GU110-BWR-black-front-01.webp)](https://github.com/joshfornow/My-e-Paper-Wiki/blob/main/tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/README.md) | [VU-2.6-GU110-BWR](https://github.com/joshfornow/My-e-Paper-Wiki/blob/main/tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/README.md) |

Example sketch: [panel.ino](https://github.com/joshfornow/My-e-Paper-Wiki/blob/main/tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/code/panel.ino).

## References from photos

| Photo                                                                                | Extracted references                                                                                                                                         |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ![VU-2.6-GU110-BWR-gray-screen-01.webp](pictures/VU-2.6-GU110-BWR-gray-screen-01.webp) | `24116-00626` (Panel module / glass ID); `B00D78211J` (Panel module / glass ID); `SE2266JS0C5` (Flex / FPC part number); `SPP1ZV1` (Panel module / glass ID) |

## Panel photos


![VU-2.6-GU110-BWR-gray-screen-01](pictures/VU-2.6-GU110-BWR-gray-screen-01.webp)

![VU-2.6-GU110-BWR-gray-screen-02](pictures/VU-2.6-GU110-BWR-gray-screen-02.webp)

![VU-2.6-GU110-BWR-gray-screen-03](pictures/VU-2.6-GU110-BWR-gray-screen-03.webp)

## Acknowledgements

This panel runs with the driver classes from [shanislav/GxEPD2_PervasiveDisplays](https://github.com/shanislav/GxEPD2_PervasiveDisplays). Thanks to [shanislav](https://github.com/shanislav) for the driver classes, I lost a lot of time trying to get this panel working before finding this repository.
