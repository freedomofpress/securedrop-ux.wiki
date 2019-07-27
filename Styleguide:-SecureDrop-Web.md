_This is the beginning of a basic, GH wiki based styleguide, to document allthings in the new 1.0 SD Source UI (in addition to clarifying some ambiguity with how it may impact Admin/Journo web UI things). It is earmarked to move from this repo to the main SD repo, in tandem with release notes for the 1.0 release in September(ish) 2019._

---
# Table Of Contents
- Icons + Artwork
  - Overview
  - Assets Table
- Typography
  - Franchise Bold
## Icons + Artwork
SecureDrop's web UIs are uniquely security-sensitive webapps, published as [Onion Services](https://hci.princeton.edu/wp-content/uploads/sites/459/2018/07/sec18-final39-1.pdf) behind `.onion` URLs. The Source UI is especially security-sensitive. As such, all Javascript and SVGs are prohibited in the Source UI. 

To allow for browser scaling w/o image degradation, all PNGs are recommended to be created at 4x their 100% sizing. To prevent "halos" when clean transparency is required around the artwork, PNGs should be generated from Adobe Illustrator or Photoshop, with no matte and in the `PNG-24` format. For most PNGs however, Sketch's "Export Selected" functionality delivers great results. Remember, type-in the `4x` in place of 1x, in the settings.

### PNG artwork
Icon | Status | Name | 100% Dimensions | Used where?
--- | --- | --- | --- | ---
![image](https://user-images.githubusercontent.com/8262612/61999754-c93a8680-b07c-11e9-987c-201035db96a5.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `cancelbutt-x-buttonblu2.png` | 9x11 | "Cancel" buttons, static
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1KqfpygCVAm_Ib98YMsaae1I75lcypeGm) | `cancelbutt-x-grimaceblu.png` | 9x11 | "Cancel" buttons, hover
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `sdfavicon32-1x.png` | 27x32 | Browser tab favicon
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `tbd` | tbd | Footer logo
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `logoimg-defaultSD_2019.png` | 500x450 | Default logo product ships with
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `lock-deep-4x.png` | tbd | Codename widget lock
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `refresh-source-sdblu4x.png` | tbd | Codename widget, refresh button static
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `refresh-source-grimblu4x.png` | tbd | Codename widget, refresh button hover
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `cancelbutt-x-grimaceblu.png` | tbd | Languages widget, globe
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `cancelbutt-x-grimaceblu.png` | tbd | Languages widget, arrow

## Typography
That unusual font in the SecureDrop lockup? It's [Franchise Bold](https://www.whatfontis.com/Franchise-Bold.font?text=SECUREDROP)!
![Franchise Font Family](https://github.com/freedomofpress/securedrop-ux/blob/master/FranchiseFont.png)

