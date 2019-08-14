_This is the beginning of a basic, GH wiki based styleguide, to document allthings in the new 1.0 SD product web UIs. It is earmarked to move from this repo to the main SD repo, in tandem with release notes for the 1.0 release in September(ish) 2019._

---
# Table Of Contents
- [**Colors**](https://github.com/freedomofpress/securedrop-ux/wiki/Styleguide:-SecureDrop-Web#colors)
- **Components** _(tbd)_
  - Buttons (Source and Newsroom)
    - _To do for 1.0 release_
  - Language selector
    - _At some point_
  - Messaging
    - To document editorial guidelines as time allows; not a priority
    - To document aspirational styling that descends from Workstation design, as time allows; not a priority
  - Source UI particulars
    - "Submit" widget (not a priority, hoping to re-do, anyway)
    - "Get Codename" widget (not a priority, hoping to re-do and to move, anyway)
  - Newsroom UI particulars
    - Heh... nothing I can think of worth documenting or aspirationally seeking to change in the web UI?
- [**Icons + Artwork**](https://github.com/freedomofpress/securedrop-ux/wiki/Styleguide:-SecureDrop-Web#icons--artwork)
  - [PNG Assets](https://github.com/freedomofpress/securedrop-ux/wiki/Styleguide:-SecureDrop-Web#png-artwork) 
  - [Scalable Vector Art](https://github.com/freedomofpress/securedrop-ux/wiki/Styleguide:-SecureDrop-Web#svg-artwork)
- **Typography**
  - In SD Identity (Franchise Bold)
  - In Product
  - On Website
## Colors

It Is | Hex | Used Where?
--- | --- | --- 
![image](https://user-images.githubusercontent.com/8262612/62015677-97035480-b162-11e9-8b06-c6c6a318dadb.png) | `#0065DB` | static hyperlinx
![image](https://user-images.githubusercontent.com/8262612/62015594-c8c7eb80-b161-11e9-97d7-772642579c80.png) | `#045FB4` | most buttons
![image](https://user-images.githubusercontent.com/8262612/62015633-2f4d0980-b162-11e9-80a9-eb6d966e7b13.png) | `#2A319D` | button & hyperlinx hover, random things
![image](https://user-images.githubusercontent.com/8262612/62015733-fb261880-b162-11e9-855e-10112c473f5a.png) | `#000C6C` | headers, _Select_ buttons
![image](https://user-images.githubusercontent.com/8262612/62015717-e184d100-b162-11e9-9d64-b527870899e7.png) | `#FF3366` | delete actions, update to OG "urgent red"

## Icons + Artwork (web product, only)
SecureDrop's web experiences are uniquely security-sensitive webapps, published as [Onion Services](https://hci.princeton.edu/wp-content/uploads/sites/459/2018/07/sec18-final39-1.pdf) behind `.onion` URLs. The Source UI is especially security-sensitive. As such, all Javascript and SVGs are prohibited in the Source UI... so all icons are done as transparent PNGs. Within the newsroom UIs, conversely, all icons are done as `font-awesome` glyphs. 

To allow for browser scaling w/o image degradation, all PNGs are recommended to be created at 4x their 100% sizing. To prevent "halos" when clean transparency is required around the artwork, PNGs should be generated from Adobe Illustrator or Photoshop, with no matte and in the `PNG-24` format. For most PNGs however, Sketch's "Export Selected" functionality delivers great results. Remember, type-in the `4x` in place of 1x, in the settings.

### PNG artwork
Icon | Status | Name | 100% Dimensions | Used where?
--- | --- | --- | --- | ---
![image](https://user-images.githubusercontent.com/8262612/61999754-c93a8680-b07c-11e9-987c-201035db96a5.png) | [Published](https://drive.google.com/open?id=1oKaY-p0LXC-WKnJ_4fCwborbXnuT0a9Z) | `cancelbutt-x-buttonblu2.png` | **9x11** | "Cancel" buttons, static
![image](https://user-images.githubusercontent.com/8262612/61999793-abb9ec80-b07d-11e9-8dea-ea937081cc8b.png) | [Published](https://drive.google.com/open?id=1KqfpygCVAm_Ib98YMsaae1I75lcypeGm) | `cancelbutt-x-grimaceblu.png` | **9x11** | "Cancel" buttons, hover
![image](https://user-images.githubusercontent.com/8262612/61999968-93e46780-b081-11e9-92fb-581c76dcdce7.png) | [Published](https://drive.google.com/open?id=1hmLVjstkl6A6lmsEWbbOr0_UN-0ioMgX) | `sdfavicon32-1x.png` | **27x32** | Browser tab favicon
![image](https://user-images.githubusercontent.com/8262612/62432141-0a691100-b6e3-11e9-95c8-12da8c995bef.png) | [Published](https://drive.google.com/open?id=1vr3gwn8daiL33s63T_kxBY-gqy_yXy4w) | `footericon-nunu.png` | **17x20** | Footer logo
![image](https://user-images.githubusercontent.com/8262612/61999977-cdb56e00-b081-11e9-8056-b467cfa97120.png) | [Published](https://drive.google.com/open?id=1rP39Pz5yVGAqRhtRGmimXVotRXHOsE_O) | `logoimg-defaultSD_2019.png` | **500x450** | Default logo product ships with
![image](https://user-images.githubusercontent.com/8262612/62000029-c5a9fe00-b082-11e9-932c-4a60e87200e7.png) | [Published](https://drive.google.com/open?id=1XsSCWZCMPNUsV60hBDsbn5W-HOa_Ry4A) | `UploadArrow_OneDotOh.png` | **66x56** | Upload icon on "Submit"
![image](https://user-images.githubusercontent.com/8262612/61999962-61d30580-b081-11e9-84c5-05e2810ac785.png) | [Published](https://drive.google.com/open?id=1XbJvqIJXS07sApjHuLbImZFJHwpBZweU) | `lock-deep-4x.png` | **12x14** | Codename widget lock
![image](https://user-images.githubusercontent.com/8262612/61999931-c2ae0e00-b080-11e9-9e16-286c1b9abc54.png) | [Published](https://drive.google.com/open?id=1VdG_eYczlNzucLoGWKVKdEDBvL5Rf9s0) | `refresh-source-sdblu4x.png` | **54x39** | Codename widget, refresh button static
![image](https://user-images.githubusercontent.com/8262612/61999937-e83b1780-b080-11e9-982c-3e4c0fc9f8d1.png) | [Published](https://drive.google.com/open?id=1YGAvv2Cydn9RgJgE3pxP1nzEhM-jXhpB) | `refresh-source-grimblu4x.png` | **54x39** | Codename widget, refresh button hover
![image](https://user-images.githubusercontent.com/8262612/62000059-934cd080-b083-11e9-99af-0a0796acd6fc.png) | [Published](https://drive.google.com/open?id=1n5AMxnbr2c4Z2mU9iem1wbH7_Lw1jsHe) | `languages-globe.png` | **14x14** | Languages widget, globe
![image](https://user-images.githubusercontent.com/8262612/62000088-fdfe0c00-b083-11e9-9a3d-d9b1d5e3c745.png) | [Published](https://drive.google.com/open?id=1NA4cX_qptRVPsrL9ExoW9Tykqz4NbVai) | `languages-arrow.png` | **7x3** | Languages widget, arrow
![image](https://user-images.githubusercontent.com/8262612/63056811-b22dce00-be9d-11e9-9371-7b6eb1b1412e.png) | TBD | `languages-arrow.png` | tbd | Codename widget, keyhole
![image](https://user-images.githubusercontent.com/8262612/63057210-95de6100-be9e-11e9-80c4-02074982ab16.png) | TBD | `languages-arrow.png` | tbd | Inline bang, urgent coral

### SVG Artwork
SVGs provided below, as scalable vector art - should it be needed. *shrugs*

Icon | Artwork | Name
--- | --- | --- 
![image](https://user-images.githubusercontent.com/8262612/61999977-cdb56e00-b081-11e9-8056-b467cfa97120.png) | [Vector Art ](https://drive.google.com/open?id=1A5paNYfxkeGaROWnJYjN3-9EjZz_vxIc) | SecureDrop Logo 
![image](https://user-images.githubusercontent.com/8262612/62000131-d9eefa80-b084-11e9-8c99-d7f5df57d65f.png) | [Vector Art ](https://drive.google.com/open?id=1sDtU1v57iyhB3HMkl_EeGT5YkThh1vlf) | Tor Onion button
![image](https://user-images.githubusercontent.com/8262612/62000159-3a7e3780-b085-11e9-91c8-71432aa3069d.png) | [Vector Art ](https://drive.google.com/open?id=1apXhTI83WvTDmoRNKXI-qEeeDIlaQnv4) | Tor Guard, Open 

## Typography
That unusual font in the SecureDrop lockup? It's [Franchise Bold](https://www.whatfontis.com/Franchise-Bold.font?text=SECUREDROP)!
![Franchise Font Family](https://github.com/freedomofpress/securedrop-ux/blob/master/FranchiseFont.png)

