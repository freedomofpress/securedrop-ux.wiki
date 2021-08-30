![Devices required to use SecureDrop](https://drive.google.com/file/d/15KX_vsP1hP_6JIKW_OxDmF13kFD4r5Ex/view?usp=sharing)
## Problem 
#### Current web-based Journalist experience is cumbersome and time-intensive.
Multi-device (6!) experience is confusing and time-involved. Dependence on, [Tails](https://tails.boum.org/) (a [live USB](https://en.wikipedia.org/wiki/Live_USB) operating system for USB sticks) burdens users with Tails usability issues, which have proven to not be trivial—despite respect and immense gratitude from *__all__* users for best-in-breed security benefits. 
![SecureDrop in its current form](https://drive.google.com/file/d/18YgubBaiVIGWUDBhmE6siNU7HbOe-Hr-/view?usp=sharing)
> <details><summary>Read More</summary>
> Time-on-task for each new check of SD by journalists within smaller news orgs imposes workflow burden that is speculated to influence source disengagement via subsequent infrequency of use by journalists; time-on-task for all users in newsrooms of all sizes, feels excessive. The current architecture's encryption needs additionally make it impossible for journalists to immediately access relevant metadata, which is hypothesized to force the creation a manual-spreadsheet "log" to overcome.
> </details>

## Solution 
#### Unified client experience in [Qubes OS](https://www.qubes-os.org/getting-started/) that will require only one laptop—no separate Live USB drives.
![SecureDrop using the Qubes OS Workstation](https://drive.google.com/file/d/10gQsOmmUq7AejVUtwCsjrg2wOCaftkQ6/view?usp=sharing)
Through use of the Qubes OS and its Virtual Machine goodness, today's dependence on multiple hardware touchpoints and software context-shifts will be eliminated to offer a more natural correspondence experience for our non-technical end users. Should this project successfully deploy, it is desired for today's Web UI for journalists to be phased-out ~2021.
> <details>
> <summary> Read More </summary>
> Qubes OS overcomes today's hardware/software security requirements via multiple VMs on one laptop. Within a VM journalists will be able browse, read, and manage fully decrypted Source submissions in a client app that matches common mental models for messaging.<br><br>
>
> Documents will be a click away from being viewed in a [Qubes' Dispoable VM window](https://www.qubes-os.org/doc/dispvm/), and the "Open Document" interaction pattern will seamlessly decrypt docs—additionally relieving that cognitive burden from users. Today's web UI will continue to exist, through at least the end of 2020. Should users desire to keep maintaining a spreadsheet log, that can also be done through a different VM on the same laptop, and with cut-and-paste.
> </details>

## Related project pages
* [**SecureDrop Client (the app itself) repo**](https://github.com/freedomofpress/securedrop-client)
  * Being built in QT; incredibly rough, and slowly maturing from "proof of concept" for an Alpha phase security audit to a usable app for deployment in Q3-2019's beta pilot.
* [**Qubes Workstation repo**](https://github.com/freedomofpress/securedrop-workstation)
  * Qubes-based SecureDrop Journalist Workstation environment for the above QT app to run on.
  * This is the code for the integration of the client with Qubes OS, including with the other required VMs.
* [**UxR Call for Participation!**](https://securedrop.org/ux-research-cfp/)
  * Securedrop.org webpage with seeder-survey to introduce the Workstation project and solicit volunteer research participants from the journalism community, who are not existing SecureDrop users.
  * Sharing through professional orgs supporting Investigative Journalists, and our friends at OpenNews.
***

## Timeline
* Feb 2018: Ideation & research began(ish)
* August 2018: Preliminary research
* September 2018: Alpha 0.1 UX & QT build begun
* October 2018: Design & RITE testing sprints begin
* November 2018: Alpha released & submitted for a security audit
  * Passed with flying colors!
* Targeting...
  * Feb 2020: Pilot testing to begin with select customers
  * Q4-2020(?): GA Release, should pilot go smoothly

## Production Outputs + Feature Prototypes 
* [Icons & Artwork as SVGs](https://github.com/freedomofpress/securedrop-ux/issues/17)
* [Dummy Content](https://drive.google.com/open?id=16ppERLy-jDlREtwKEmrAT5HCdC3ogcyN_OPsf5HUTQg)
* [Messages & Text Strings Audit](https://docs.google.com/spreadsheets/d/1JTZ6XTSmtMmoiXEcgnxnHtQczAnjLuRdajbYQxpO2-U/edit?usp=sharing)
  * DRAFT Source-of-truth doc for what language should be used where; examines existing language that may already be in the build, against what's recommended against evidence created from user testing.
* [Gherkin Sandbox](https://docs.google.com/document/d/1iVsDkh1enNmkfOpNp3PUbgIRsI0vtSZHW1pAP9BS_4E/edit?usp=sharing)
  * Where spec'ing in Gherkin is worked out, before cutting-and-pasting final Story content into relevant GitHub Issue w/in the Client repo. No, this author is not a Gherkin rockstar—so any/all critique to make things easier for y'all, is welcome! :)
> <details><summary><b>Export Functionality</b></summary>
> <p>.</p>
> <p>Currently there are 2 solutions for Export; our preferred <a href="https://github.com/freedomofpress/securedrop-client/wiki/Styleguide#export"><em>Briefcase</em> flow</a>, and then the more piecemeal <em>file-by-file</em> implementation more likely to happen for Beta. Should the latter be pursued, auto-attaching devices to the [SD-workstation] VM might be an option. Briefcase is our GA preference, tho, as we anticipate a multi-file experience akin to a shopping cart to better meet user needs, than the tedium of navigating menus/dialogs for each exported file.</p>
> <p><b><a href="https://projects.invisionapp.com/prototype/DownloadAnimations2-cjsdq65vv000lb50163y2hf5k/play/">» File-By-File Export</b></a> <em>...click link to view prototype.</em>
> <ul><li><b>General</b></li>
> <ul><li>This is a VERY old prototype, and its size was optimized to facilitate remote user testing</li>
> <li>The content on the overlay-guide panel was iterated on 3x, following clear feedback from users in testing.</li>
> <ul><li>The overlay panel itself may be styled a touch different to align it with the visual design, but the instructional graphics and written content would remain the same.</li>
> <li>When you see a bright yellow rectangle with a pink arrow over it, click on it—and you will see animation(s) fudged.</li></ul></li></ul>
> <li><b>Begin:</b> Within <em>benign artichoke</em>...</li>
> <li><b>Click:</b> "Export" on file wrapper.jpg</li>
> <ul><li>Prototype assumes user has not already attached a device, and that Qubes cannot auto-attach devices to disp-VMs.</li>
> <li>If in fact Qubes will be able to attach devices automagically, then the dialog on this screen will appear w/o the attachment messaging bubble(s) in the background.</li></ul> 
><li><b>Click:</b> "Show Me How" (assuming you want to endeavor the not-automatic-attachment flow)
>     <ul><li>Follow instructions</li>
>     <li>Note: It has been noted that the instructions incorrectly advise the user must click on the "+" when in fact the whole bar is acceptable to get the same results. Instructions wd be updated, accordingly.</li></ul>
>   <li><b>Click:</b> Qubes' attachment widget</li>
>   <li><b>Click:</b> Sys-USB 2-3: SAFE USB-04</li>
>   <li><b>Click:</b> sd-workstation (once or twice—until the yellow box w/ pink circle appears)</li>
>   <li><b>Click:</b> yellow box w/ pink circle, 'till it disappears</li>
>   <ul><li>Leave "Encryption" option unchecked (because that functionality will be reserved for Qubes FileManager in preferred <em>Briefcase</em> flow) and click "Export"</b></li>
>   <li>Click through yellow rectangle arrows, to see UI messaging to user as export happens</li></ul></p>
> </details>

## User Research Informing Project
* **[Q22019 Iterative User Testing](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation-Testing:-3rd-Round-(Q2-2019))** (findings, participant stats, discussion guides, etc.)
* **[Q42018 Iterative User Testing](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation-Testing:-2nd-Round-(Q4-2018))** (findings, participant stats, discussion guides, etc.)
  * Last prototype from Q42018's user testing [this discussion guide page](https://docs.google.com/document/d/1WkGQWtut9tt686wld5CPHltDVmY1J_JEyAtH_kS_aFk/edit?usp=sharing), and click-path w/ available functionality is described towards the end of the above GDoc
  * _Link above updated 11 Dec 2018_
* [UxR Issues Tracking](https://docs.google.com/spreadsheets/d/1B7B8P9qEcOLT3IoBQS-6LEIb8jxTRNoFuSY1z_kyEbA/edit?usp=sharing)
  * What is the status of a feature (validated or invalidated) in testing? What is its priority? 
* [Findings report](https://drive.google.com/open?id=1HCWU1LlhACt7nX1a02mZripq7539AAcXb1mf47C9MrM) from **2018's Journalist Discovery interviews**
* 1st Research round, [loose findings & interactive wireframes](https://github.com/freedomofpress/securedrop-workstation/issues/117#issuecomment-414409563) from August 2018's Preliminary Journalist Workstation usability study.
***

## Archived Design Explorations
**note: Effective 2019 Feb, all ongoing ux tasks are being tracked within this repo's Issues.**

See [Workstation Issues](https://github.com/freedomofpress/securedrop-ux/projects/3), or visit the [UX Meetings](https://github.com/freedomofpress/securedrop-ux/wiki/Meetings) page to see archived notes on past design reviews, or to see what's on the agenda for (and/or possibly RSVP to?) the next design review! 


> <details><summary><b>Single-Screen Wireframes</b></summary>
> <table>
>  <tr>
>  <td><a href="https://drive.google.com/open?id=11XKCSKmyt9T3j3Vg1tBDQyLQS76Odmx4"><b>MVP Client Framework</b></a>
>  <ul><li>Client GUI framework for Alpha release</li>
>     <ul><li>Minimization of current framework for Beta, shown in the rest of the wireframes</li><li>Omits the far-left column to expedite getting Alpha built.</li></ul>
>   </ul></td>
>   </tr>
>  <tr>
>  <td><a href="https://drive.google.com/open?id=1GxXbYgQAR7nHlnvXxPFZ_oeA1NmZmf0e"><b>Conversation Threading w/ ID Badges</b></a>
>  <ul><li>Journalist IDs will never be shown (as of now) to Sources; in the Client UI however, they will be shown to the Newsroom users.</li>
>     <li>ID badge currently consists of a colored square (one of TBD set rotating colors) and the first letter of the identified user's username.</li><li>If/when first/last names of Journalists are scoped-in to the Web UI (and thus the Client UI), this letter will be for the Journalist's first name.</li>
>   </ul></td>
>   </tr>
>   <tr>
>    <td><a href="https://drive.google.com/open?id=1OPoeT1PWHUQxNLDm93Gi3ceC537ei2Or"><b>"Action Required" Toast Directive</b></a>: Note: edge-case shown in this particular screen.
>   <ul><li>Errors without security implications should have a<a href="https://drive.google.com/open?id=1gEexnGrLixWHaMsval0F7lTR-Bl0RcOE">pouty-face icon</a>.</li><li>The error shown in the linked PNG is a unique instance, when the system failed to send a message in the prior session; so, it gets the <a href="https://drive.google.com/open?id=1uWlcRVs56bhXcLdoQLkTqVxVjHYFt_Ir">sendfail</a> artwork.
>   </li></ul>
>   </td>
>   </tr>
>   <tr>
>     <td><a href="https://drive.google.com/open?id=1tt4BnpiGBL-Fi4bykOv5hJy08-clC4ZP"><b>Sign In</b> from working Offline</b></a>.
>   <ul><li>Not a modal.<li>Ideally pane would drop-down from top, but it could also open in the middle of the screen *shrugs*.</li><li>If user clicks area outside pane, pane should go away #nomodes.</li></ul>
>  </td>
>   </tr>
>   <tr>
>    <td><a href="https://drive.google.com/open?id=1c9gF1aC4fPILqYKIi4Md4udk2WRgaeGc"><b>Sign In Error</b></a>
>   <ul><li>Graphical treatment replaces "Sign In" H1's footprint w/in window.</li><li>Uses<a href="https://drive.google.com/open?id=1gEexnGrLixWHaMsval0F7lTR-Bl0RcOE"> pouty-face icon</a> to signify non-threatening user error.</li><ul>
>  </td>
>   </tr>
>   <tr>
>    <td>Dialog: <a href="https://drive.google.com/open?id=1WnGlCfrqr-6ObWOLfzhUw2MWtHU8t4id"><b>Opening New Disposable VM</b></a>
> <ul><li>Opens when a user chooses to view a document or opts to view help text</li><li>Automatically closes when Disposable VM opens w/ target content</li><li>Note contextual text at end of message; shd match activity</li></ul>
>   </td>
>   </tr>
> </table> 
> </details>

> <details><summary><b>Clickable interaction patterns, by task/functionality</b></summary>
>  <table>
>   <tr>
>   <td><a href="https://projects.invisionapp.com/prototype/Reply-cjnzmojdb000lzz01w00v0jtc/play/a32f5ac7"><b>Composing & Sending Reply</b></a>. <ul><li>Lots of time-based things and activity messaging in this one.</li><li>Alternate treatment shown for <em>activity messaging</em> that I'm leaning more in favor of, then prior pattern of re-using the footprint occupied by the "Refresh" button and timestamp.</li><ul><li>Thoughts, in Gitter?</li></ul><li>Should a Reply fail to transmit for any reason, <a href="https://projects.invisionapp.com/prototype/SD-IWS-OpenOops-cjnpmazdx00flvk01ik6y2dhl/play/0cf6509e">this is a prior prototype</a> done to rough-out just those things.</td><td>01 Nov 2018</td>
>   <tr>
>  <td><a href="https://invis.io/EUOVALO94RZ"><b>Deletion of Source Account, Messages & Files</b></a>. Click-through directions and other details on intro screen for prototype.</td><td>28 Oct 2018</td>
>  </tr>
>  <td><a href="https://projects.invisionapp.com/prototype/SD-IWS-DownloadDecrypt-cjnp346am00f0vk019tyfqvke/play/0cf6509e"><b>Activity status (upper-left of screen) & Download/Decrypt messaging.</b></a> Click desktop icon in opening screen, then click signin button; then watch. Click on 6.4mb file to see file download/decrypt flow. No further action on that file is built into this prototype.</td><td>26 Oct 2018</td>
> </tr>
> <tr>
> <td><a href="https://projects.invisionapp.com/prototype/IWS-v11b-cjntu3tbl00jzvk01s2y94y6s/play/ded98b55"><b>Export With & Without Drive Attached</b></a>.
> <ul><li>Prototype simulates Client sniffing USB attached to VM in Qubes. On Step-4 of the prototype, pause to see automagic activity messaging in upper-left (currently timed at ~2.5secs in my prototype).</li><li>If a drive is attached at the time the user clicks "export", <a href="https://drive.google.com/open?id=1VxxjYAOMm2UZkVgqQhnaGOJSLtW2x2zp">this dialog</a> should appear.</li><li>If the user checked the "Don't show next time" thingy on the dialog last time, <a href="https://drive.google.com/open?id=1JYzoiU4_aY_ggI2smao-X_mqBCRvhssq">this is the view/functionality</a> to show them now.<li>"Save With Encryption" flow is also built-in to this prototype. <ul><li>It's a little messy at the end with things moving around, but the core functionality is there.</li><li>Select Mathieu Dandernault and Hayley Wickenheiser in prototype, then click "Save."</li><li>See the lovely activity messaging fly along time top!</li></ul></li></ul>
> </td><td>26 Oct 2018</td>
> </tr>
> </table>
> </details>
***
#### 30 January
**Visual Design Things**
- First [live-ish prototype-ish](https://invis.io/BPQ9BI74H7J); just clicking around the first 4 Source Accounts at the top, works. 
- It's a nice way to see the current VisDe direction, with some interactivity. This will continue to get built-out and iterated upon for showing VisDe, going forward.
***
#### 17 January
**Visual Design Things**
- Reviewed progress in UX Meeting. 
- Presented: 
  - [David Bowie](https://drive.google.com/open?id=1zMeXjieAUqfkxvOnSsdjN-uxccylL0U5)
    - Berry/blue color schema, with dark bar at top
    - Larger-scale hexagons pattern in background
    - Cyan error messaging contrast color
  - [Elton John](https://drive.google.com/open?id=1Aa4-0mAi3N7Ai5oEolxujFg41Sy2z_2V)
    - Electric blue & purple color schema, with light bar at top
    - Smaller-scale hexagons pattern in background
    - Magenta error messaging contrast color
  - [LogJam](https://drive.google.com/open?id=1JSPLHmpZFFvLRJqQnA78ENKIyktknLD8)
    - Shows Tor "button" in upper-right, and a really bad way to present multi-error messaging
- Notes [here](https://github.com/freedomofpress/securedrop-ux/wiki/UX-meeting-20190117)
***

#### 21 December
**Visual Design Things**
A few iterations on what was presented last week, and next-steps discussion.
- [Deliverables shown](https://drive.google.com/open?id=1VNBeU_brFiTTE3zBaKLO32m-DcCCmMbH)
- Crit notes from review w/ @eloquence, in the comments w/in the [master GH Issue](https://github.com/freedomofpress/securedrop-ux/issues/16#issuecomment-449461727).
##### Notes on this round's mockups:
- Bub-01, Bub-02, and StarCol-01 all show different stylistic approaches to doing convo bubbles
- Bub-03 shows the direction from Bub-02 extended to factor-in files
- ClickThru3 shows what messaging to Sources and internal messaging among just the newsroom team, could look like as both visible in the same window. Also demonstrates option of showing all journalist messages in a solid bubble, and working with the ux paradigm of "Sender = white, Recipient = dark" for bubble coloration.
- Things changed since last review: Interactive starring in its own column on the left, added
    Logo rotated
- LouisVuitton-ish patterning of messages pane, removed
***

#### 13 December
**Visual Design: First Pass**
Rough mockups approaching look/feel considerations. These include use of color, use of typography, graphic styling, and general use of icons, in the client... as well as some Qubes things. [**TEAM FEEDBACK**](https://github.com/freedomofpress/securedrop-ux/issues/16#issuecomment-447067814) _from review in UX meeting_
* [Nina's 1st Pass Mockups](https://drive.google.com/open?id=1d45gpSUjKFWAYtfDH1kkEXukpD3Nk6RH) 
   * Two rough "Directions" to be refined further.
   * Does one or the other appeal to you more, and why?
   * What is working and what is not working, in one or the other?
* [XFCE theme screencaps](https://drive.google.com/open?id=1LreYN1YlL4xjrRhERLTs_kkmyARM96xC)
* [Screencaps](https://drive.google.com/open?id=19qEdgSjMb35AyKBylwm5s-AgIJzxfDQi) of analogous apps 
     * Some of these are mockups of imaginary apps that other designers did and uploaded to Behance, some are of existing apps. 
     * WhatsApp and Signal appear to be the most frequently used in place of SD, at newsrooms, for Source communication—so it's important to consider their aesthetics and interaction patterns in the choices we make with our client.
     * Do some of these resonate with you? Which ones? Would you like the client to take inspiration from some? Let me know!

**What do you guys want?**
- Do any of the analogous messaging app designs in the analogous directory resonate with what you'd like to see for the SecureDrop Client?
- Dark, Light, don't matter?

**Brand considerations:**
- Do we want to tout the SecureDrop brand?
- Would showing the brand present security risks?
- Would presenting the brand simply be obnoxious?
- Would it be helpful to users to boldly remind them which app they're using with the SD brand?

**Color considerations:**
- Legibility to live humans staring at content on a bright monitor
- Legibility to snooping cameras seeking to capture information from a digital screen
- What's simply pleasing or soothing?
- On-brand without looking corporate-blue?

**In testing, journalists expressed:**
- An excitement for something sleek, clean, and modern
- An intereest in seeing encryption/decryption things made visible & easy
- A desire for features that facilitate team collaboration & workflow
  - Who's seen what?
  - Who's replied to which Sources?
  - Private messaging among newsroom folks within Source views, desirable
- A general disdain for ever throwing things away; so, anything to help sort signal from noise, good.
  - Maybe starring isn't so bad after all?
- Concerns with exposing real names and/or photos to Sources

**Qubes things:**

_VM Window Styling_
- Working off "Flat" XFCE theme with thinned sides & bottom edges
  - No window bevels, outlines, or overlaid gradients
  - No black dropshadows; each colorway should have its own darkened color dropshadow for text and for the window itself.
  - No rounded corners... as 2 rounded corners at the top and two square corners at the bottom appears dated, and 4 rounded corners would look wonky in the Disp-VM viewer apps.
  - Kill the far-left and 4th-right button at the top of the windows, as they'll be more likely to cause confusion than provide beneficial utility.

_Desktop(s)_
- Something with texture that's not distracting (so, a nature image) will help visually boost the VM windows up from the desktop—something that noticeably does not happen with the flat-color desktops.
- The exploding-Qubes logo thing is darn nifty, but too similar to the SecureDrop logo
***

#### 27 Oct
* [Quickie Prototype](https://projects.invisionapp.com/prototype/SD-IWS-OpenOops-cjnpmazdx00flvk01ik6y2dhl/play/0cf6509e) to demonstrate functionality and notifications involved in a send-fail message. 

A likely edge-case, but still something that seems very important to get users on asap upon signing in... but without the "OMGWTF!" anxiety error-bangs and warnings could promote, in the security-sensitive environment. All semiotics and visual design treatments (UI specifics) are WIPs. This is just to demonstrate core expected behaviors, and where things should appear in the UI.
***

#### 24 Oct: 2.2 UxR sprint 
* 2 users, 2 newsrooms
* [Invision prototype](https://projects.invisionapp.com/prototype/SD-IWS-DownloadDecrypt-cjnp346am00f0vk019tyfqvke/play/0cf6509e) that demonstrates time-based activity messages and download/decryption
  * Click desktop icon
  * Click sign-in button
  * Observe: activity messaging in top-left of screen, and contextually where relevant
  * Click: Benign Artichoke's 6.4mb file, to see download/decrypt. Entire bar is supposed to be clickable, at the start.
* [Invision prototype](https://invis.io/R8OODHKSWY3#/326526160_0_New_-_JB_On-_OFFLINE) that demonstrates view and export flows
  * Benign Artichoke's 6.4mb file may be viewed. Window currently only close'able via VM window's "x" button
  * Same file may be exported.
    * Click on the graphic of the fly-out menu in the wizard, to fudge the system automatically detecting an attached drive.
    * If you click "Next" that assumes the user failed at attaching their drive.
***

#### 17 Oct: 2.2 UxR sprint 
* 1 user, 1 newsroom
  * More participants TBD
* [Invision prototype](https://projects.invisionapp.com/share/R8OODHKSWY3#/screens/326526193)
  * Note: at end of discussion guide below, nav-paths are outlined.
  * Primary updates to this prototype were addition of activity messaging and attach-USB wizard(ish)
* [Updated discussion guide](https://projects.invisionapp.com/share/R8OODHKSWY3#/screens/326526193)

**Prototype to be updated from the 2.1 UxR sprint as follows:**
- [x] Add toast messaging for [opening disp-VMs](https://drive.google.com/open?id=1xt4k_fdYS7OHoSNXp8OZmU1C6t_Oc-ia) and delete
- [x] Refinements to Attach USB wizard(ish), including pings from OS wrt attached drive status
- [x] Update ordering-by-chronology and mix-in responded-to messages in Beta screen
- [ ] Add "Seen By" in Beta screen
- [x] Update [available "Export" window ](https://drive.google.com/open?id=1tfjIBjdgIMecG3jdoJk2OPLhoErD3gnl) functionality
- [x] Add Refresh-bar messaging wrt downloading/decrypting, and grey bars over preview text while things decrypt

**Running Themes To Address**
* Problem: User expectations management remains incomplete
  * Iterative Solution: Add more toast messages where appropriate—confirm delete action, and what was deleted; confirm downloaded files?; when opening disposable VMs (see above), etc.
* Problem: Users confused with regards to what is encrypted/decrypted and downloaded, and when.
  * Iterative Solution: Update "Refresh" text throughout processes to better communicate to users what's going on and when
    * When downloading messages from server
    * When decrypting messages
    * Possibly to tweak "Last Refresh" details to include decryption/download language
  * Iterative Solution: To discuss with Jen, timing/lag wrt decrypting message text upon load—if it makes sense, will add grey-bars indicating activity where preview text should be in Sources List pane.
* Problem: Users confused by many things upon entering prototype; "I see read/unread but don't remember having seen those Sources before," when do I take files to the SVS, etc.
  * Iterative Solution: Update framing of prototype/session in script.
***

#### 16 Oct: Findings & Action Items from 2.1 UxR sprint (Oct 10th, 11th, and 15th)
* 5 users, 3 newsrooms
* Focus on Online/Offline, Sign In, and overall comprehension of what's being looked at  
* Export & Save functionality, introduced with last participant
* Most recent [Invision prototype](https://invis.io/72OJI1R8DTF) tested against (updated through 2.1 sprint 3x w/ minor tweeks)
* Findings Report (3pg GDoc)
> <details><summary>2.1 UxR Sprint: Findings & Action Items</summary>.</details>
***

#### 11 Oct: 2.1 UxR sprint, continued 
* 2 users, same newsroom
* [Invision prototype](https://invis.io/72OJI1R8DTF) _note: linked prototype includes file viewing/exporting functionality that was not shown or reviewed in research sessions_
  * Remove re-authentication when a user signs-in, goes offline, then goes back online
  * Updated read/unread pattern to load first-view upon sign-in with selected message being the most recent "Read," with all unreads shown above
  * Tweaked to language on files in all states
  * Tweaked language on offline/online banner to improve comprehension and actionability
***

#### 10 Oct: Alpha Build Delivery 
* Woo! Meeting between Jen, Nicholas, and Erik, to coordinate bridging wireframes into code
* [Nina's mockup](https://drive.google.com/open?id=11XKCSKmyt9T3j3Vg1tBDQyLQS76Odmx4) to eliminate far-left column on wireframes to simplify Alpha GUI to meet MVP reqs for auditors
* [GDoc with dummy content](https://docs.google.com/document/d/16ppERLy-jDlREtwKEmrAT5HCdC3ogcyN_OPsf5HUTQg/edit?usp=sharing), for prototypes and live build
***

#### 10 Oct: 2.1 UxR sprint
* Sprint conducted across 3 days of testing
* [Invision prototype](https://invis.io/ZWOIRDBDVUM) for testing today with 2 users from 2 newsrooms
  * Online/Offline redone to offer more clarity to users
  * Other assorted updates viewable in "Findings and Action Items" from prior session
***

#### 01 Oct: 2nd Round of UxR Testing Begins
* [2-4 RITE studies](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation-Testing:-2nd-Round-(Sept-Oct-2018)) will be conducted through October and early November. More about [RITE testing](https://uxmag.com/articles/the-rite-way-to-prototype).
  * Testing segmented into "sprints" numbered similarly to software releases, to group participants viewing similar features/functionality to facilitate iteration and reporting.
* [Invision prototype](https://invis.io/WROF204HKT3) for the 2.0 UxR sprint, tested with 2 users from 2 newsrooms.
> <details><summary>1st Iteration: Findings & Action Items</summary>
> <p>-</p>
> <p><em>Hi/lo observations from testing, below. <a href="https://docs.google.com/document/d/1oDm13LbyNSee1Fxf5kKr4HUApSkyslNhhIEc-LUXN6w/edit?usp=sharing">Detailed findings are in the linked GDoc;</a> fully anonymized, and open for comments.</em></p>
> <h2>Online/Offline</h2>
> <ul>
> <li>Not clear. Most significant actionable issue between both participants.
> <li>Subtlety in colors, italicization, etc., totally washed-over both users'
> heads
> <li>Combined with confusion around encryption/decryption status of shown
> content, both emerged in parallel as highest priorities for next iteration.
> <li>Seeing unread messages in Offline mode, confusing—as workflows unlikely to
> reproduce in reality.
> <li><strong>Next Iteration Action(s):</strong> <ul>
>  <li>2-state Offline/Online banner w/ "Go Online" and "Last Refresh" and a
> hard-refresh button, include
>  <li>Interstitial sign-in pane between clicking the app icon and initial client
> view; Erik's <a href="https://github.com/freedomofpress/securedrop-workstation/issues/153#issuecomment-425263554">ASCI sketch</a> for reference
>  <li>Remove "Unread" messages from initial view in Offline mode</li> </ul>
> </li> </ul>
> <h2>General</h2>
> <ul>
> <li>Need messaging to confirm successful action completion, and where actions
> took place (local, server, both)
> <li>"Conversations" concept confusing (Note: bucket nested within Sources list, to separate newsroom-reciprocated correspondence from un-reciprocated submissions)
> <li>Timestamp(s) in messaging pane too small/pale
> <li>Discoverability issues with "Reply To" block
> <li>Pointers on message bubbles, confusing
> <li>Language: "Export" more functionally clear than "Save"
> <li>Attached file things generally clear, some bumps to smooth-out
> <li>Idea validated that "Pick things to delete" as a dropdown item on a single
> Source, would be useful.
> <li><strong>Next Iteration Action(s):</strong> <ul>
>  <li>Include toast messaging—initially, for "Delete" flow, and with explicit
> messaging
>  <li>Update "Delete Source" language to "Delete Account"
>  <li>Remove "Conversations" bucket (currently nested within Source's list)
>  <li>Simplify read/unread paradigm, with removed "offline" state and
> "Conversations"
>  <li>Change all uses of "Save" to "Export"
>  <li>Add Download icon, and omit word "Decrypt" in initial view—but note
> decryption happening in-progress.
>  <li>Include "Latest Action" verbiage on messaging pane timestamp, and improve
> visible discovery
>  <li>Include big paper-airplane-like button in "Reply To" field
>  <li>Kill the bubble pointers, make less bubbly-looking
> </details>  
***
#### 27 Sept: Quickie team walkthrough of the past week's updates
* Download/Save/View things updated, per Erik convo
* Avatars removed per Jen/Erik citations of scope limitations (likely to carry into Beta)
* Beta screen kept in first slide for reference, but otherwise this is the beginning of the split between Alpha-only and Beta-only prototypes. 
* Remember, mind the pink arrows at the top of [this not-fully-clickable prototype](https://invis.io/SUOAITNB3VE#/322224343_On_Load_-3-_-1-). To view particulars re: file-download/save states, hot spots are all over that little area. Click on any area of the screen, and hot-spots will show in blue for where you can click to get somewhere. :)

> <details><Summary>Feedback Highlights</Summary>
> <ul><li>(Jen) Option to delete individual messages or files?
> <ul><li>Group discussion followed, consensus that "messages" should not get cluttered with an individual-delete option, but that files should.
> </ul>
> <li>NOTE: Icons in the downloaded file are placeholders-only... finding the right icons.
> <li>Team love for the Magritte-inspired Admin icon; perhaps users will share that love? 🗡 
> <li>Team love for the loading animation. No comment on the proposed-logic of heads-up'ing users to long download times for files over 50mb
> <li>Michael: How about different colors or canned-illustrations/emojis to delineate different users in Source list?
> <ul><li>Convo redirects to how that could be useful for journalists to distinguish among one another.
> <li>Nina created <a href="https://drive.google.com/open?id=174Pi1M2iVsMlwC8kROtQmaGs8P_tiLP2">these journalist weebles</a> a coupla years ago; could adapt into a series of <a href="https://drive.google.com/open?id=1f3IsYq6Sb-lxUP5zQBXA4kHRovEN-1eZ">rotating avatar placeholders</a> for Beta, if time. Wd need to know how many journalists are typically in each SD news org, tho, and design a few more than what anticipated max is.</ul>
></ul>
></summary>
***
#### 25 Sept: Implement follow-up items and distinctions between Alpha and Beta functionality
* Client chrome framework also updated, see [analogous client screenshots](https://drive.google.com/open?id=1zElTMzOmw6hBjUKt9RoS1zokQZpLRh-b) for reference
  * Skype, WhatsApp, Signal, Telegram, and Proton Mail, all cited by users in research as other apps used—a consideration.
* [Not-really-clickable wireframes](https://invis.io/74O89V3HSGU#/321759560_On_Load_-3-), use pink-arrows at top.

> <details><Summary>Feedback Highlights</Summary>
> <ul><li> Avatar pics not in scope for Alpha, maaybe for Beta; wd create dependency on showing in Source interface, too.
> <li>For user-account level functionality, "Sign Out" is all, for now. To change passwords, users will need to login to the web interface... so, that should at least get mentioned.
> <li>Docs need to download and decrypt from the SVS first, then may be viewable
> <ul><li>Simply the download can be a slow process, because of all the security measures. 100mb files can take up to an hour.
> <li>"View All" would crash the machine, as that'd force it to open multiple disposable VMs at once... :)</ul>
> <li>Download, Export, Save, View, etc. flow/things
> <ul><li>"Export" means "Save," which will also prompt a dialog to ask a user if they want to save to another VM or to insert a USB drive... which  makes no sense. Erik looking into how to circumvent that.
> </ul><li>"Show/Hide" widget in password fields, pls to have
> <li>Currently Sources cannot submit multiple files; so rule would need to exist to show files together, if submitted w/in an hour of each other (or something). 
> <li>Team read/unread device, Erik really not into the color bars; for testing, let's at least transition to "Seen By" 
> </details>

***
 

#### 13 Sept: Research & Design Review 
* Research = Evidence = Informed Decisions. Quick-read findings = come one, come all! :)
  * [Findings Report](https://drive.google.com/open?id=1HCWU1LlhACt7nX1a02mZripq7539AAcXb1mf47C9MrM)  
  * [Data Synthesis](https://drive.google.com/open?id=15ZQS1Z9ZnaFmes3B56nJeq_3Wkbo8B4WknslvRyri8Y)
* [Interactive wireframes](https://invis.io/27O1AEPXTGA) 

> <details><Summary>Action Items</Summary>
> <br/><b>Next Steps </b>
> <ol>
>  <li>Coordinate with Nick on QT GUI things
>  <li>Put new stories into spreadsheet, as they correspond with the below feature/functionality things
>  <li>Content Audit  <ul>
>   <li>Shd be done of Source interface, asap; too much conflicting terminology
>   <li>Have ready for Thursday's UX meeting, that Anxhelo has RSVP'd to via Ellio 
>    </ul>
>  <li>Wireframes: split into 2 separate directions  <ul>
>   <li>"Post Alpha" for exploring all the neat ideas
>    <ul><li>Keep all the things shown today, and as time permits iterate on neat things; otherwise, not a priority</ul>
>   <li>0.1 Alpha, to reflect what is needed for the Auditor release.
>    <ul><li>Strip all the not-to-include things, and focus on this for iteration and dev.</ul></ul>
>  <li>Wireframe iterations (spelled-out, below)
>  <li>Wireframe advanced flows for 0.1 Alpha  <ul>
>   <li>What does opening a doc look like?
>   <li>What does exporting a document look like?
>   <li>What do delete flows look like?
>   <li>Modals: will we ever force users into a modal?   <ul>
>    <li>Probably, yes, to "Destroy" but nothing else? </ul></ul>
>  <li>Qubes stuff: not an immediate priority  <ul>
>   <li>Yes, meeting with their team at some point wd be great
>   <li>Should prepare things for said meeting
>   <li>Explore filing UX issues in GitHub?   <ul>
>    <li>Who's David? Jen said he'd done this and found success </ul></ul>
>  <li>GUI/VisDe: not an immediate priority, but some guidance to/with Nick is
> </ol>
> <p>
> <strong>Interface/feature iteration decisions</strong> 
> <ul> 
>   <li>Assume 1 laptop, many users, for now; team has research to do, yet to
> decide
>   <li>Alpha MUST   <ul>
>    <li>Login
>    <li>Trash concept
>    <li>Offline mode (Should)
>    <li>Star (grr!)
>    <li>Export functionality
>    <li>Multi-select (should or must) </ul>
>   <li>Alpha WON'T   <ul>
>    <li>Search concept (note: not even search by username?)
>    <li>"Reset Source"
>    <li>Team read/unread (seen by)
>    <li>Que (vs send) concept (we should send real-time, no need to sync)
>    <li>Onion share
>    <li>No response to Source in offline mode; just show "must be online to
> compose response" message (or keep blank, or something)
>    <li>Excerpt length widget
>    <li>Merge feature too complicated for first release </ul>
>   <li>No PIN at offline login   <ul>
>    <li>Possibly username, ok </ul>
>   <li>"Team Read/Unread" for MVP   <ul>
>    <li>"Seen By" will be useful; team read/unread bar, shd be tested </ul>
>   <li>"Trash/Destroy" functionality for 0.1 Alpha   <ul>
>    <li>Will put super-user role and duration-to-destroy preference setting for
> Admins as "Could" for 0.1 Alpha, as command-line can do that?</ul>
>   <li>Tagging and Source or task assignment a-la GitHub   <ul>
>    <li>Not action-items for now, shelved for later iteration</ul>
>   <li>Private notes among journalists or a common "Scratchpad"   <ul>
>    <li>Will explore a very rudimentary "Newsroom Stratchpad" for 0.1 Alpha
>    <li>Robust chat-like stuff with @user notifications, good to explore for
> post-MVP
>    <li>Middle-ground option, good to explore for MVP</ul></ul>
> </p>
> </details>


> <details> 
> <summary>Feedback Notes</summary>
> <h4>...from morning UX Meeting</h4>
> <ul><li><a href="https://github.com/freedomofpress/securedrop-ux/wiki/UX-meeting-20180913">UX Meeting Notes</a></ul>
> <h4>...from afternoon FOP Team Preso</h4>
> <ul>
> <li>Qubes OS change proposals <ul>
>  <li>Grub menu—Erik clarifies it should only take 4 seconds to boot. 
>  <li>Nina requests all things not branded "Qubes" to be hidden—and if not, to be presented in a more expected fashion to users (so visually, less afterhought-y)
> <ul><li>Note: Issue is not with aesthetics, issue is with confusing users not accustomed to working with experimental/open-source projects intended for dev audiences. OMGWTF fatigue needs to be reduced as much as possible, given security-sensitive nature of work.</ul>
>  <li>Ideally, if Grub to exist on user machine, should be hidden (users will not understand what Grub is, even if it takes only 4seconds)
>  <li>Erik: We can propose, unlikely Qubes team will implement most
> <li>PIN & Password things <ul>
>  <li>Kill PIN, doesn't seem to offer much value  <ul>
>   <li>Nina: Put-in, to at least include in a use log who's been viewing the SD offline
>   <li>Erik: Users could at least enter their username, there? Yet Another PIN feels excessive (Jen agrees on the latter).
>   <li>Erik adds that any user who loggs into this machine at this point, has full administrative access (NA: really?!)
>   <li>N&E to take offline
> <li>Read/Unread <ul>
>  <li>Erik asks about vertical bar "intended to be a counter?"  <ul>
>   <li>Counter could be whom *exactly* has viewed this
>   <li>Erik: seeing whom specifically has read something, could offer legit more value than fuzzy-logic of bar brightness? Re: "Seen By" pattern such as in Facebook.
> <li>Trash flow 
> <ul>
>  <li>Erik introduces, qualifies concept as shown is a "shared trash"
>  <li>Jen says it makes sense and seems "very useful," especially for distributed teams
>  <li>Mikael or Kev mentions deletion policy during sync'ing; an implementation detail
>  <li>Jen: Auto-delete after 14 days a good call
>  <li>Erik: As I recall, spreadsheets used to track who's checked SD and who uses with what submission… benefits of additional logging and what may be missing from this set of wireframes? Here you see view of what everyone's saying—makes it much easier to see what everyone's working on.</li> 
> </ul>
> <li>Mikael or Kev—interested in "Editor" role, asks if it implies assignment editor role to assign journalists to pursue sources 
> <ul>
>  <li>Nina: Clarifies "Editor" as simply a super-user permissioning thing to restrict access to whom can immediately Destroy (vs trash) things, create new users, etc.
>  <li>Mikael or Kev: ok, that sounds cool
>  <li>Erik: It'd be interesting to think of like a GitHub type flow to assign responsibility to Sources, assign Triaging responsibility, etc., for future stuff.
>  <li>Nina: mentions tagging as interesting opportunity explored some time ago; explains value as outlined in 2yr/ago wireframes.
>  <li>Jen: Yep, Tags could be useful
> </ul>
> <li>Jen: Spreadsheet also used to track who is working on stories that have not onboarded to SD but also working on documents, and agrees that "Seen By" is also useful. Tags could also be useful. 
> <ul>
>  <li>Jen: Private notes among Journalists—like stickies on shared meatspace documents—could also be useful/fun to think about. "I shared this with Charles in the newsroom, he'll be looking at them?  
> <li>Mikael or Kev: Like a website's chat interface between different journalists?   
> <li>Yeah, that's like what it could look like.
> <li>Conor: Even something as simple as a scratch-pad that anybody could post to and identifies username. Something that all journalists have read/write or append-only access to. Could accommodate (same spreadsheet workflow) w/o jarring security reqs
>   <li>Erik: A per-device notepad that's in this client could be valuable as a first feature.
>   <li>Nina: Cites customer support-chat flyout-tab chat pane as an option?</li>  
> </ul>
> <li>Erik: Terminology audit in the Source interface would be valuable; too many concepts/functionality bits referenced by different language across U
> <li>Josh: I'm interested in the research, and in the Qubes usability stuff. Qubes was created for super technical people, and we're creating something here for non-technical users.
> <ul>
>  <li>Erik: We can remove entire boot menu from Qubes because it was just on my machine
>  <li>We should set-up mtng w/ Qubes folks. I only expect that a few might get done, but that'd be better than zero. Maybe there's an existing library that can bundle-up notifications? What easy wins might there be, what can be put into a long-term backlog?
>  <li>Jen: David filed many UX issues to date for Qubes, and that could also be a path
>  <li>Erik: We could get you (Nina) a Qubes workstation to play with?</li> 
> </ul>
> </ul>
>
> <h4>Follow-up 1:1 with Erik:</h4>
> <ul>
> <li>FYI: wireframes "look" like a webapp, not QT app <ul>
>  <li>Discussed w/ Nick in AM meeting
>  <li>QT looks more like Windows 3.1; good to sync w/ Nick to familiarize myself more with OEM GUI offerings with QT toolkit.
> <li>Things to "Must" for Alpha 
> <ul>
>  <li>Login
>  <li>Trash concept
>  <li>Offline mode (Should)
>  <li>Star (grr!)
>  <li>Export functionality
>  <li>Multi-select (should or must)
> </ul>
> <li>Things to remove for Alpha 
> <ul>
>  <li>Search concept (note: not even search by username?)
>  <li>"Reset Source"
>  <li>Team read/unread (seen by)
>  <li>Que (vs send) concept (we should send real-time, no need to sync)
>  <li>Onion share
>  <li>No response to Source in offline mode; just show "must be online to compose response" message (or keep blank, or something)
>  <li>Excerpt length widget
>  <li>Merge feature too complicated for first release
> </ul>
> <li>Decision for 0.1 Alpha on 1UPL vs MUPL tbd; technical research to do 
> <ul>
>  <li>Assume that for now it will be more than one user per laptop
>  <li>For offline mode don't show anything user specific? 
> </ul>
> <li>Me: Would it help to track all these features on the Stories spreadsheet? 
> <ul>
>  <li>Erik: Sure, that'd be great—just let's
>  <li>As you have time available we should wireframe advanced functionality
> </ul>
> <li>Flows good to wireframe next: 
> <ul>
>  <li>What does opening a doc look like?
>  <li>What does exporting a document look like?
>  <li>What do delete flows look like?
>  <li>Modals: will we ever force users into a modal?  
> <ul>
>   <li>Probably, yes, to "Destroy" but nothing else?
> </ul></ul>
> <li>Styling of QT styles "nice to have" for auditor, but generally irrelevant to them—usability affordances, excepted. 
> <ul>
>  <li>If we have time before then, it'd be great to do styles—but they're so not a priority.</li> </ul>
> </ul>
></details>

***
#### 11 Sept: Qubes Workflow Review
Nina/Erik quickie call to validate Nina's takeaway assumptions from last week's intro to Qubes and the Alpha vision.
* Qubes/Client [Workflow Diagram](https://drive.google.com/open?id=11VlZG1hcpzq5I8t-DpjxqpBcGCwIIz0Z)

> <details>
> <summary>Feedback Notes</summary>
> <h4>Feedback Highlights:</h4>
> <ul>
> <li>Co-branding = nope; Source interface only, contextually relevant there
> <li>Discussion re: user password management. To avoid "Post-It On Monitor" user hacks to poor usability w/ stringent security mandates, I'd like to recommend a password manager and 1-2 analog alternatives (and why they're recommended) as part of the install and/or training documentation.
> <li>Step #3
> <ul>
>   <li>Window branding is Qubes (Erik sent screenshot); password characters show as bullets
>   <li>1 text entry field, a progress bar, no button.
>   <li>Some confusing text as attribution to Qubes tech partner; wd like to suggest a recommendation for them to consider as an alternative, citing prob/solution rationale.
>   <li>Boot/progress bar continues regardless of when user does Auth-01
> </ul>
> <li>Step #4
> <ul>
>   <li> No actual button, user expected to just hit return. Would also like to include recommended messaging or button option in communication with Qubes team.
>   <li> Nope, Qubes has been booting the whole time
> </ul>
> <li>Step #5
> <ul>
>   <li>Erik timed, ~15sec boot time
>   <li>Tasks should all be invisible on properly setup machine
> </ul>
> <li>Step #6
> <ul>
>   <li>Also Qubes branded dialog; password characters shown as bullets
>   <li>No 2FA
> </ul>
> <li>Step #8 
> <ul>
>   <li>"No VMs Running" not entirely true, but to the technically-oblivious details unimportant
>   <li>Yep, SD icon on desktop can automagically execute expected SD load steps
>   <li>Step #9; discussion ensued re: issues around multi-user/single-laptop client and assumptions around how a "Load client with decrypted data from last session" could work. Also discussed issues wrt needing internet connectivity to do SD app authentication; current assumption from Erik/Jen = flow would only have app needing to auth with server to download/decrypt. Can't store SD server password, locally. Tabled discussion for later, Erik to followup with Jen... meanwhile, Nina wireframing how a few different options can work, in click-thrus to review on Thursday.
> </ul>
> </details>

***
#### 06 Sept: Wireframes Review
Nina presented [this PDF](https://drive.google.com/open?id=1x-ycb4uj5eqilGdmjNBNqRLmCS1nOfQg) and reviewed in person with Eric. 

**Assumptions:**
* Icons all rough/PoC only; no visual-design (typography, color, iconography) reflected in wireframes.
* Wireframes outline ideas for envisioned functional experience; not yet broken-out by release feasibility (so yes, assuming a few things shown are not MVP priority).
* Decryption/Encryption specifics and launch flow, unknown at time of drafting.
* Inclusion of _taggging_ functionality in today or the future, unknown (was in discussion when I was last involved in the project in 2017).

> <details>
> <summary>Feedback Highlights</summary>
> <ul>
> <li>_Triage_ a nice idea, but likely a cognitive burden for 90% of newsroom customers who don't have the volume to merit its value.
> <li>_Trash_ flow interesting, possible solution to issues already in discussion re: cold storage.
> <li>Read/Unread bolding paradigm potentially confusing if applied to full team vs individual user
> <li>Timestamp only on latest correspondence, as security measure
> <li>Things needing consideration: server-sync, offline/online viewing, initial Qubes decryption flow.
> <li>Erik shares hypothesis that today's spreadsheet logs a likely process hack to assist journalists track who communicated about what, given inability to see anything from Sources today via decryption/encryption flows; interested to probe on in further research.
> <ul>
> </details>


Team generated docs to track feature prioritization and general discussion/ideation:
* Erik/Jen's preliminary [User Stories spreadsheet](https://drive.google.com/open?id=1DQEQp-0e6zN-pCPa0qqY-MGtmpc2SN5mzUsR4nEkpCQ).
* Early (Apr 2018) [GitHub Issue discussion](https://github.com/freedomofpress/securedrop-workstation/issues/89) re: Qubes GUI opportunities, w/ Jen mockups
* As general *reference* a [collection of static screenshots](https://drive.google.com/open?id=1zElTMzOmw6hBjUKt9RoS1zokQZpLRh-b) of existing and speculated messaging apps. Good to see how different variations on a theme can be executed, and more efficient than experimenting with a thousand things other people have already done.
* Nina's [Feb 2017 wireframes](https://drive.google.com/open?id=1kYw-iSDdFKUpmR4oCRWRgN2jmfPFi7j2) for web UI that show assignment and tagging concepts