---
permalink: /screens/266/BWR/SE2266JS0C5/
redirect_from:
  - /screens/266/BWR/SE2266JS0C5/README.html
title: "SE2266JS0C5 — 2.6-inch BWR e-paper panel"
description: "SE2266JS0C5 2.6-inch BWR e-paper panel from VU-2.6-GU110-BWR. Flex markings, photos, and driver notes."
---

# SE2266JS0C5

SE2266JS0C5 is a 2.6-inch BWR e-paper panel. From Vusion VU-2.6-GU110-BWR ESL tags.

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
| [![VU-2.6-GU110-BWR](../../../../tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/pictures/VU-2.6-GU110-BWR-black-front-01.webp)](/My-e-Paper-Wiki/tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/) | [VU-2.6-GU110-BWR](/My-e-Paper-Wiki/tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/) |

Example sketch: [panel.ino](../../../../tags/vusion-ses_imagotag/VU-2.6-GU110-BWR/code/panel.ino).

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

