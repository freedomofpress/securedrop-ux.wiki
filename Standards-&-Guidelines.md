## Introduction 

The user-facing portion of SecureDrop exists on two distinct platforms—the [**SecureDrop Workstation**](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation) experience on a Qubes OS laptop, and three distinct web experiences (Sources, Journalists, Admins)—that folks work with on the [Tor Browser](https://tb-manual.torproject.org/about/), or on Tor within the [Tails OS](https://tails.boum.org/) experience. It is suggested that Sources use Tor from Tails, but it's unlikely that most do; whereas for Journalist and Admin users it is a requirement. The Journalist experience (JI) is a web UI, whereas the Admin experience is mostly on the command-line.

Accordingly the SecureDrop UIs are split between [QT](https://www.qt.io/) created clients (a main client and an updater client), and Javascript-free (mostly) web pages. For the Source UI, everything must work without Javascript—and for the Journalist UI, "nice to have" things can require Javascript, but the core experience must work without it. All of the "No Javascript" stuff, is to enable users to access SecureDrop from their Tor Browser with its [security setting set to "Safest."](https://tb-manual.torproject.org/security-settings/) For design, the primary impacts are 1. No use of Google (or other remote) font libraries, and 2. No dynamic anythings... from :active states on buttons, to reflecting the number of (or named) items to delete, download, etc. 

Everything has been migrated into Figma, from 2018 and on. @ninavizz created most of those files, and may be reached with any questions. To learn about how we use Figma with SecureDrop, all you could ever want and more » boom!

### Color
Documented below are _most_ colors both in current use, and depreciated. 

It is important to adjust color values in production, when the positioning of objects together creates a [helation effect](https://medium.com/@huedoku/halation-is-not-magic-rather-its-4017d0b12434), or [an adjacent color value changes the perceived color value](https://www.designersreviewofbooks.com/2010/10/interaction-of-color-by-josef-albers/) of a standardized hex value. It is important for designers to recognize these situations, and to modify colors accordingly—and communicate those deviations from standardized colors, to developers. 

Related reading: The [racialized language behind Josef Albers' color theory](https://hyperallergic.com/345021/the-linguistic-overlap-of-color-theory-and-racism/) pedagogy.
![CoreColours2](https://user-images.githubusercontent.com/8262612/153639125-654a5b64-574c-4b1b-8121-09f81b052f8f.png)

### Web UIs
#### History + Overview
#### Typography
Google Fonts' [**Arimo** variable font family](https://fonts.google.com/specimen/Arimo), is what we've chosen to standardize to in all Web UIs. Its [variable](https://web.dev/variable-fonts/) weights are 400-700. 

<details><summary>Why Ari-whaa??</summary><p>Fonts in Tor Browser w/o Javascript are limited to the fonts whitelisted by TorProject, what Tor ships with, and whatever a user may have on their machine. Because SecureDrop is all anti-surveillance & stuff, unlike many products, we have zero idea which platforms (Mac, Win, Lin) most frequently use it. @ninavizz initiated a long investigation to better understand all of this, determined to crack the typography nut within Tor.</p><p>For a while we were using Noto Sans, of the understanding that Tor installed with it. Then @MichaelZ <a href="https://github.com/freedomofpress/securedrop/issues/6211#issuecomment-1026934236">picked-up that investigation</a> more recently (when implementing the flow-inversion design), emerging from it with Arimo as the clear choice—because Noto Sans is not downloaded for Latin characters... and the Noto for Latin characters, is +3mb big, anyway.</p></details>

#### Patterns

### Workstation (QT) UIs
#### History + Overview
In 2018 the Qubes Workstation began development. [This page](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation) was created & gives a nice overview for folks new to SD-land, around the hows, whys, and early design/research explorations, choices, etc. 
- [QSS](https://doc.qt.io/qt-5/stylesheet-syntax.html) is QTs "almost kind of but not really" adoption of CSS. It is stated to be current to CSS2 for QT5.14, and does not support properties like line-height. Documentation is sparse and remains unclear around which selectors/classes are supported in which version of QT vs are not. Allie and Gonzalo have busted their humps, to get this stuff straight—much respect!

#### Typography
#### Patterns