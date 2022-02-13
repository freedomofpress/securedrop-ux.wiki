## Introduction 

Most things exist in more specificity [in SecureDrop's Figma](https://www.figma.com/team_invite/redeem/DCuxY7a7cdKqtYWpiwCKap), so this page is more of a source-of-truth guide, as well as a quick-reference cheatsheet.

### Color
Documented below are _most_ colors both in current use, and depreciated. 

It is important to adjust color values in production, when the positioning of objects together creates a [helation effect](https://medium.com/@huedoku/halation-is-not-magic-rather-its-4017d0b12434), or [an adjacent color value changes the perceived color value](https://www.designersreviewofbooks.com/2010/10/interaction-of-color-by-josef-albers/) of a standardized hex value. It is important for designers to recognize these situations, and to modify colors accordingly—and communicate those deviations from standardized colors, to developers. 

Related reading: The [racialized language behind Josef Albers' color theory](https://hyperallergic.com/345021/the-linguistic-overlap-of-color-theory-and-racism/) pedagogy.
![CoreColours2](https://user-images.githubusercontent.com/8262612/153639125-654a5b64-574c-4b1b-8121-09f81b052f8f.png)

### Web UIs
#### History + Overview
— tbd —
#### Typography
G00gle Fonts' [**Arimo** variable font family](https://fonts.google.com/specimen/Arimo), is what we've chosen to standardize to in all Web UIs. Its [variable](https://web.dev/variable-fonts/) weights are 400-700. 

<details><summary>Why Ari-whaa??</summary><p>Fonts in Tor Browser w/o Javascript are limited to the fonts whitelisted by TorProject, what Tor ships with, and whatever a user may have on their machine. Because SecureDrop is all anti-surveillance & stuff, unlike many products, we have zero idea which platforms (Mac, Win, Lin) most frequently use it. @ninavizz initiated a long investigation to better understand all of this, determined to crack the typography nut within Tor.</p><p>For a while we were using Noto Sans, of the understanding that Tor installed with it. Then @MichaelZ <a href="https://github.com/freedomofpress/securedrop/issues/6211#issuecomment-1026934236">picked-up that investigation</a> more recently (when implementing the flow-inversion design), emerging from it with Arimo as the clear choice—because Noto Sans is not downloaded for Latin characters... and the Noto for Latin characters, is +3mb big, anyway.</p></details>

The "Flow Inversion" design direction being implemented in 2022 in the Source UI, draws from [styles defined on this page, in Figma.](https://www.figma.com/file/rHT1RE7zpNttqIGdZpPkhQ/SI_FlowInversion-deux?node-id=572%3A4727). 

**Of Note:** All pages in Figma apart from the "Frankenstein E" page in the "Flow Inversion" Figma file (what's linked to, above), use the font _Noto Sans_. Likewise, most of the other SI Figma files use _Arial_. For the long and storied history of typography in the Web UIs (TL;DR, targeted multi-platform optimization despite Tor w/o JS challenges) using font families nobody's _that_ excited about, see discussion in Issues SDUX[81](https://github.com/freedomofpress/securedrop-ux/issues/81) and SD[6211](https://github.com/freedomofpress/securedrop/issues/6211#issuecomment-1026934236).
<img width="810" alt="Screen Shot 2022-02-12 at 6 06 53 PM" src="https://user-images.githubusercontent.com/8262612/153735365-d1e4e0db-1c1d-426a-9869-4b9663f296ff.png">

#### Patterns
— tbd —

### Workstation (QT) UIs
#### History + Overview
In 2018 the Qubes Workstation began development. [This page](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation) was created & gives a nice overview for folks new to SD-land, around the hows, whys, and early design/research explorations, choices, etc. 
- [QSS](https://doc.qt.io/qt-5/stylesheet-syntax.html) is QTs "almost kind of but not really" adoption of CSS. It is stated to be current to CSS2 for QT5.14, and does not support properties like line-height. Documentation is sparse and remains unclear around which selectors/classes are supported in which version of QT vs are not. Allie and Gonzalo have busted their humps, to get this stuff straight—much respect!

#### Typography

G00gle Fonts' [**Montserrat** font family](https://fonts.google.com/specimen/Montserrat) and [**SourceSans Pro** font family](https://fonts.google.com/specimen/Source+Sans+Pro) are what we've chosen to standardize around for the Qubes client UIs. 

#### Patterns
— tbd —