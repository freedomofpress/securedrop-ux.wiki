## All Platforms 

Touchpoints exist in more specificity [in SecureDrop's Figma](https://www.figma.com/team_invite/redeem/DCuxY7a7cdKqtYWpiwCKap). This page is more of a source-of-truth guide with rationale/reasoning shared for systemic design decisions, as well as a quick-reference cheatsheet.

### Color
Documented below are _most_ colors both in current use, and depreciated; both in the Workstation client, and the Web UIs. 

It is important to adjust color values in production, when the positioning of objects together creates a [helation effect](https://medium.com/@huedoku/halation-is-not-magic-rather-its-4017d0b12434), or [an adjacent color value changes the perceived color value](https://www.designersreviewofbooks.com/2010/10/interaction-of-color-by-josef-albers/) of a standardized hex value. It is important for designers to recognize these situations, and to modify colors accordingly—and communicate those deviations from standardized colors, to developers. 

Related reading: The [racialized language behind Josef Albers' color theory](https://hyperallergic.com/345021/the-linguistic-overlap-of-color-theory-and-racism/) pedagogy.
![CoreColours2](https://user-images.githubusercontent.com/8262612/153639125-654a5b64-574c-4b1b-8121-09f81b052f8f.png)

### Iconography
Crisply rendered solid [pictographic](https://saffroninteractive.com/a-brief-history-of-pictograms-and-ideograms/) icons that prioritize simple clarity over style, angled corners & line terminals over rounded ones, are solid art (vs line art) that carefully balance proportions of negative/positive space to facilitate legibility at small sizes, and that communicate clear semiotics that cross cultural ideals as widely as possible, have been the goal for choosing or creating new icons and glyphs for SecureDrop, since ~2018ish. 

The "solid/sharp" icons in [**G00gle's Material** icon family](https://material.io/resources/icons/?style=baseline) have been adopted throughout the Web and SDW UIs, and have been nina's go-to resource for glyphs, for both SecureDrop and Qubes. Sometimes custom icons do need to get made (example: the floating head atop squared shoulders, is awful for a generic "user" icon—and my weebles are far cuter), and when those are, targeting the Material icon style from artwork sourced at [The Noun Project](https://thenounproject.com/) (all open source) or Font Awesome (some open source), has been embraced. 

<details><summary>Historically <a href="https://fontawesome.com/"><b>Font Awesome</b></a> had been used...</summary><p>in part because of their mass adoption by the development community, and in part because they're a font family and therefore more efficient to use than PNGs. When Tor began whitelisting fonts for added security to the Tor Browser, that rendered all the FA glyphs in the Web UIs as Tofu—and PNGs have since been adopted... along with replacements to improve the quality of glyphs, as time has permitted.</p> <p>I (nina) personally dislike Font Awesome for a few reasons: first, their stroke terminals are all rounded, which at small sizes contributes to icons rendering "globby." Second, their proportions I also find to be awkward, the smaller an icon is rendered. Third, their semiotics trend North American, to the exclusion of other cultures, on some things; not at all on purpose. It's just a project led by developers, not designers... which is no diss on developers! Just—well, designers don't design server architectures, for a reason. Same logic... :).</p>

<p>Stylistically G00gle's Material Icons family have also been the rendering target, when glyphs picked-up from either TheNounProject or Font Awesome have been adapted for use by SecureDrop. Material's icon family is been tested extensively—in large part because G00gle just has that money to spend—and in part because it's a project led by designers. [IBM's icon library](https://www.ibm.com/design/language/iconography/ui-icons/library) is highly stylized to their brand needs, but has also been led by a team of phenomenal designers—and tested extensively for semiotics with their targeted customers.</p></details> 

![1*kcT41A5GvXp8XrjHjiuc4A](https://user-images.githubusercontent.com/8262612/153775371-1173ebfe-f94c-4842-889b-242c18a06654.png)



# Web UIs (Source + JI)
### History + Overview
There are three different experiences for each of our three different user roles—internally referenced as the **Source Interface** (SI), the **Journalist Interface** (JI), and the **Admin Interface** (AI). The latter is mostly just one screen—as the Admin's dominant experience is with the command line (CLI) in Tails. 

All SecureDrop Web UIs are optimised to work with the <a href="https://tb-manual.torproject.org/security-settings/">Tor Browser set to work in "Safest" mode</a>. The SI is only available as an .onion, and journalists are strongly encouraged to use the JI in Tor Browser's _Safest_ mode. What's the significance? Mostly that **Javascript, SVGs, and non-whitelisted (so, most) fonts, are all blocked from use**; which doesn't seem like a big deal, but in practice is quite a big deal for shaping an experience that is intuitive...  

<details><summary>Continue Reading</summary> ...and usable to folks more cognitively "trained" by everyday consumer web experiences. These limitations are why users can only upload a single file, today; why there is no "processing" state or spinner when an upload is happening; why a clear error message cannot display when a user selects a file that's more than 500mb; and, why all error/success messages are hard-coded into pages. 
<br/>
<p>SecureDrop's earliest UIs were built and shaped by OSS developers whose expertise were security and Python. While the desire for usability was certainly strong, an <i>awareness</i> of consumer web experience norms and how conditioned most folks nowadays are to those things, wasn't really present. An initial, <a href="https://github.com/freedomofpress/securedrop-docs/tree/875b02dbb5308b4d1e2a70e50ea5bb13ce1c4d55/docs/images/manual/screenshots">light redesign happened in 2016</a>, and the branding was updated in 2019. That, combined with resource scarcity, kept the front-end development of the JI, AI, and SI, sparse over the years. The "Inverted Flow" redesign of the Source UI is the first major step towards bringing the SI more inline with UX best practices for consumer software experiences.</p></details> 
 
### Typography
G00gle Fonts open licensed [**Arimo** variable font family](https://fonts.google.com/specimen/Arimo), is what we've chosen to standardize to in all Web UIs. Its [variable](https://web.dev/variable-fonts/) weights are 400-700. It's body use is specified to be 400 weight and 13px `font-size` over 21px `line-height`, with 0.25px `letter-spacing`, 12px `paragraph-spacing`, and #3D3D3D `color`.

<details><summary>Why Ari-whaa??</summary><p>Fonts in Tor Browser w/o Javascript are limited to the fonts whitelisted by TorProject, what Tor ships with, and whatever a user may have on their machine. Because SecureDrop is all anti-surveillance & stuff, unlike many products, we have zero idea which platforms (Mac, Win, Lin) most frequently use it. @ninavizz initiated a long investigation to better understand all of this, determined to crack the typography nut within Tor.</p><p>For a while we were using Noto Sans, of the understanding that Tor installed with it. Then @MichaelZ <a href="https://github.com/freedomofpress/securedrop/issues/6211#issuecomment-1026934236">picked-up that investigation</a> more recently (when implementing the flow-inversion design), emerging from it with Arimo as the clear choice—because Noto Sans is not downloaded for Latin characters... and the Noto for Latin characters, is +3mb big, anyway.</p></details>

The "Flow Inversion" design direction being implemented in 2022 in the Source UI, draws from [styles defined on this page, in Figma](https://www.figma.com/file/rHT1RE7zpNttqIGdZpPkhQ/SI_FlowInversion-deux?node-id=572%3A4727). 

<img width="810" alt="Screen Shot 2022-02-13 at 12 06 01 AM" src="https://user-images.githubusercontent.com/8262612/153744705-3ca725ea-f9d3-40d7-a893-bc723bcb7bc0.png">

**Of Note:** All pages in Figma apart from the "Frankenstein E" page in the "Flow Inversion" Figma file (what's linked to, above), use the font _Noto Sans_. Likewise, most of the other SI Figma files use _Arial_. For the long and storied history of typography in the Web UIs (TL;DR, targeted multi-platform optimization despite Tor w/o JS challenges) using font families nobody's _that_ excited about, see discussion in Issues SDUX[81](https://github.com/freedomofpress/securedrop-ux/issues/81) and SD[6211](https://github.com/freedomofpress/securedrop/issues/6211#issuecomment-1026934236).

### Components + Patterns
#### Source UI
The design system looking forward (from early 2022), is being updated in two separate releases. First, from the ["Frankenstein E" design direction](https://www.figma.com/file/rHT1RE7zpNttqIGdZpPkhQ/SI_FlowInversion-deux?node-id=572%3A4727). Second, from the [full Inverted Flow design direction](https://www.figma.com/file/rHT1RE7zpNttqIGdZpPkhQ/SI_FlowInversion-deux?node-id=400%3A1938) (as it is in Figma, now). The pieces and components as described in GitHub tickets and the Figma, are shown below. Interactive patterns have been discussed, and as much as possible are shown in Figma. The below is mostly to guide team conversation.
<details><summary>Targeted Users</summary> —tbd— </details>
<details><summary>Design Brief</summary> —summarize interaction model + rationale for design choices; tbd— </details>
<details><summary>Core Components</summary> —tbd— </details>
<details><summary>Upload/Compose box</summary> —tbd— </details>
<details><summary>Replies box</summary> —tbd— </details>
<details><summary>Source <i>Safety</i> Guide</summary> —tbd— </details>
<details><summary>Source <i>User</i> Guide</summary> —tbd— </details>
<details><summary>Footer</summary> —tbd— </details>
<details><summary>Licensing</summary> —icons, fonts, attribution for ux contribs, tbd— </details>


#### Journalist/Admin Experience
The SASS controlling the JI/AI screens is shared with today's (as of this writing) SI. The "Inverted Flow" direction is being coded to give the SI its own styles. As such, the JI/AI will live on, appearing slightly different from the SI. The JI also does use Javascript, but is coded to gracefully degrade. Because the SD team is developing the Workstation experience as the next-generation of SecureDrop, the JI is likely to be phased-out... so does not receive much UX love. The AI is TBD, but also receives little love as its users are heavily trained and expected to be comfortable on the command-line.
<details><summary>Targeted Users</summary> —tbd— </details>
<details><summary>Design Brief</summary> —summarize interaction model + rationale for design choices; tbd— </details>
<details><summary>Core Components</summary> —tbd— </details>
<details><summary>Safe Delete</summary> —tbd— </details>
<details><summary>Admin page</summary> —tbd— </details>
<details><summary>Footer</summary> —tbd— </details>

# Workstation (QT) UIs
## History + Overview
In 2018 the Qubes Workstation began development. [This page](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation) was created & gives a nice overview for folks new to SD-land, around the hows, whys, and early design/research explorations, choices, etc. 
- [QSS](https://doc.qt.io/qt-5/stylesheet-syntax.html) is QTs "almost kind of but not really" adoption of CSS. It is stated to be current to CSS2 for QT5.14, and does not support properties like line-height. Documentation is sparse and remains unclear around which selectors/classes are supported in which version of QT vs are not. Allie and Gonzalo have busted their humps, to get this stuff straight—much respect!

## Typography
G00gle Fonts open licensed [**Montserrat**](https://fonts.google.com/specimen/Montserrat) font family and [**SourceSans Pro** font family](https://fonts.google.com/specimen/Source+Sans+Pro) are what we've chosen to standardize around for the Qubes client UIs. 

![SDW_TypeSpecimins4](https://user-images.githubusercontent.com/8262612/153776483-f095f7c8-694f-46ef-bfad-c9d1eab49287.png)

[**Montserrat**](https://fonts.google.com/specimen/Montserrat) is a used for most elements. It's a wider letterform that's both elegant and highly legible in all-caps labels, and in small groupings of words. Montserrat's tall x-height and round letterforms suit its legibility in single sentences and small groupings of words. However, those same attributes wan its legibility when used in paragraphs; especially multiple paragraphs. Its design was inspired by storefront signage in Buenos Aries, and as a typeface that is slightly more expressive and decorative than purely utilitarian, it is considered a _display_ typeface.

[**Source Sans Pro**](https://fonts.google.com/specimen/Source+Sans+Pro) is a narrower letterform, optimised for use on screens and in UIs. It's clear legibility in long sentences and paragraphs is unusually pleasing for a sans-serif font. Source Sans Pro was designed for Adobe as its first open-source typeface. 

Source San Pro being a distinctly narrower font than Montserrat, the two compliment each other nicely to deliver a UI with strong legibility among all components, and clear hierarchies between components. Areas with denser text, or where stuffing the most characters into a width-confined space without compromise to legibility is important, get Source Sans Pro. All other areas, get Montserrat. 


## Design System
All primary UI components & styling have been documented in our [**SDW Design System on Figma**](https://www.figma.com/file/vs52zFnp5zpEHfCnTI0R3U/Design-System-Library?node-id=261%3A2592). For all states, hex specs, pixel-perfect specs, artwork, interactivity—on buttons, menus, dialogs, and more—go there!

## Components aka "Functional Regions"
![Functional Regions — Beta](https://user-images.githubusercontent.com/8262612/153741354-20138fa6-a660-4f7d-a547-6608b69e23f5.png)
