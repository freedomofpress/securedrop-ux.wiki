## Eighteen users, to date. They break-down, accordingly:
* 2/3 of participants were estimated to be between 36 and 75 years old.
* Most participants were white, with 1 European PoC, and 1 American PoC. Gender appears about half-and-half along the binary. 
  * Increased attention is desired for future studies to more aggressively recruit from marginalized populations, and from journalists working with organizations outside North America.
* 17% of participants work outside North America.
* 6 folks that have never used SecureDrop, 12 existing users.
* 4 freelance journalists, and 14 newsroom staffers from 7 newsrooms
  * Among the 7 newsrooms using SecureDrop, each has trained an average of 4.3 journalists, but only an average of 1.5 are regularly "willing to use SecureDrop." 
  * 4 of the 7 newsrooms have journalists across multiple offices using or needing SecureDrop resources.
* Every-other-week appears to be the average rate at which participants check their current SDs.
  * Two newsrooms check very infrequently, and the rest between every few days and every day.
* [More About Testing Participants](https://docs.google.com/spreadsheets/d/1B7B8P9qEcOLT3IoBQS-6LEIb8jxTRNoFuSY1z_kyEbA/edit?usp=sharing) in more detail (see _Participants_ tabs at bottom of GSheet).


<table>
<tr>
<td><img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vSeStC8Wd_rx-b_KLysPq9j-OZs0BR8lvPx5YcoCzelMRU3-sONPj0sUkaZeiwf-y1J3HSaJ6lHNAys/pubchart?oid=1325033565&amp;format=image"></td> 

<td><img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vSeStC8Wd_rx-b_KLysPq9j-OZs0BR8lvPx5YcoCzelMRU3-sONPj0sUkaZeiwf-y1J3HSaJ6lHNAys/pubchart?oid=1709490558&amp;format=image"></td>

<td><img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vSeStC8Wd_rx-b_KLysPq9j-OZs0BR8lvPx5YcoCzelMRU3-sONPj0sUkaZeiwf-y1J3HSaJ6lHNAys/pubchart?oid=382135215&format=image"></td>
</tr>
</table>

## What's being tested, and how'd it do?
* [**Spreadsheet**](https://docs.google.com/spreadsheets/d/1B7B8P9qEcOLT3IoBQS-6LEIb8jxTRNoFuSY1z_kyEbA/edit#gid=0) tracking flows, features, and functionality being looked at. 
  * Detailed findings and insights are in the **Testing Insights Matrix** tab.
    * Insights collaboratively compiled between Nina and Erik, after each session—beginning with p12; earlier participants, ~75% of things put into spreadsheet.
  * _Fancy charts up above are from more detailed info on test participants to date, on the second tab of the spreadsheet_

## Iterative Studies
### 2.7 UxR Sprint (2.6 redo): Early December
2 participants (including last week's)
- Both +40
- Both self-described "experts"
- Both trained in security things, one existing SD user
- Both staff IJs w/ lengthy tenures in journalism

**Top shared findings:**
- Both participants expected a new window to pop-up to compose replies in
- Neither participants cited likeness to messaging paradigm, but both recognized email paradigm
- Both delighted by use of disposable VMs for viewing documents
- Both confused by "Detaching Drive" Qubes dialog, that followed "Attaching Drive" dialog—but then successfully continued in the export task with the automatically opened "Save As" window.
  - Sidenote: Hypothesizing this could be very confusing for users when not in the middle of an export task; if simply attaching a drive, what will they be left thinking after seeing that "Detachment" message?
> <details><summary><b>First participant highlights</b></summary>
> .
><p>Top Findings:
> <ul><li> Participant seemed to be pressed for time and somewhat distracted</li>
> <li>"(current system kvetches)... if this is any faster, I'll have a party at my house!"</li>
> <li>Inquired about a "Download All" button for files</li>
> <ul><li>"there’s never a situation where I don’t want to download (any files)."</li></ul>
> <li>"Oh, another VM for the file. Exciting!"</li>
> <li>Confused by Qubes "Detatching Device" message that follows "Attaching Device," but moved on to save file via new save-as window, anyway.</li></ul></p>
> </details>
> <details><summary><b>Second participant highlights</b></summary>
>.
> <p>Top Findings:
> <ul><li>Lots of room for disorientation in the viewer applications w/in the disposable VM</li>
> <li>Encryption to self a nice to have</li>
> <li>Found #3 confusing in export instructions</li>
> <li>Didn't spot status bar; could be visibility issue, or just static prototype issue</li>
> <li>Was interested in scanning metadata to learn about file before opening</li>
> <li>Printing as secure sharing (so recipient could not re-forward digitally)</li>
> <li>Confused by Qubes "Detatching Device" message that follows "Attaching Device," but moved on to save file via new save-as window, anyway.</li></ul></p>
> </details>
- [Discussion Guide w/ Prototype Links](https://docs.google.com/document/d/1WkGQWtut9tt686wld5CPHltDVmY1J_JEyAtH_kS_aFk/edit?usp=sharing)
  - Studio prototype skipped, Craft prototype refactored accordingly:
     - 1/3 size reduction
     - Font sizes all increased to facilitate remote-testing needs (vs reflecting actual client design interests) 
     - All objects updated to match optimised library items, to improve performance
     - Published to support in-browser scaling
     - Debugged w/ help from Erik :)
***
### 2.6 UxR Sprint: week of 26 Nov
- 1 Participant
**NO FINDINGS:** Prototype(s) buggy, participant offered to reschedule
  - Participant had established repor w/ FPF folks via past trainings
  - Prototype files had been fully refactored to address issues from prior week; despite that, one minor bug proved to be a roadblock.
  - Tools capability to mimic Qubes dropdown/flyout in connecting a USB drive, proving very difficult to accurately reproduce in Nina's WYSIWYG prototyping tools (yep, plural).
  - Nina/Erik delayed further scheduling for next week, to prioritize fully smoothing-out prototypes this week.
- Staff editor
- 10-15yrs as a journo
- Tech fluence: Expert: I'm comfortable writing code or taking things apart to see how they work
- Two-Factor Authentication, PGP/GPG encryption, Full-disk encryption, GitHub, Signal, Tor, Windows, mac OS
Familiar with SD
- [Discussion Guide w/ Prototype Links](https://docs.google.com/document/d/1vA0p1LNzNv-cBaqKU-JjQIuWDATA7H0WIDsifbEuCDA/edit?usp=sharing)
***

### 2.5 UxR Sprint: Week of 19 Nov
- 4 Participants
- None, existing SecureDrop Users
- **First user** 
  - From South Africa but currently in NA
  - Freelancer
  - Not familiar with VMs. 
  - Uses WhatsApp for encrypted comms.
  - Only just heard about SD through survey.
- **Second user**
  - In South America
  - Linux user
  - Familiar with VMs, Encryption, etc.; Whonix 
  - Not highly technical
  - Uses Mailvelope for encrypted comms. 
  - Familiar with SD and had previously spoken with Micah about possibly getting it for his newsroom.
- **Third user**
  - In North America
  - Linux user
  - Familiar with VMs, Mac user
  - Moderately technical
  - Reporter for a local corp-owned newsroom; not much IJ experience, it seemed (didn't ask).
  - Prototype performance issues with this one.
> <details><summary><b>Top Findings</b></summary>
>.
> <p><b>3rd Participant</b>
> <ul><li>I was surprised at how little encryption seemed to be happening"<li>
> <li>"Interface felt sleek and tidy"
> <li>Need to resize to fit prototype better in browser window (waaay shrink!)</li>
> <li>Overall strong concidence in system</li>
> <li>Positive iteration on attach wizard; an improvement. Possible TMI for a single screen?</li>
> <li>For later refinement of app: Messaging in "Save As" should be smarter, more caveating around this stuff; to revisit once braoder app more resolved.</li></ul> </p>
><p><b>2nd & 1st Participants</b>
> <ul><li>Instructions— could refine wrt #2</li>
> <li> BACKUP PLAN!! Must always have one, be more careful to not over-write older versions of prototypes.</li>
> <li>Font sizing needs to be more easily legible for users for prototype, while full frame fitting into window better; bigger to-do</li>
> <ul><li>Export flow remains troublesome; second user (ESL) REALLY struggled</li>
> <li>Paper airplane button (knockout on the SD qube) "is obtuse"</li>
> <li>How much are we evoking Email vs Chat?</li><ul></p>
> </details>
- Findings roughed-out in "Testing Insights Matrix" tab of [spreadsheet](https://docs.google.com/spreadsheets/d/1B7B8P9qEcOLT3IoBQS-6LEIb8jxTRNoFuSY1z_kyEbA/edit#gid=0), yet to cut/paste quotes. Noteworthy moments are summarized in awful all-caps, though.
- [Discussion Guide w/ Prototype Links](https://docs.google.com/document/d/1o0-htRxQWcVbeXg_vS5NUqdggQtPdUruSDkAYz17CgI/edit?usp=sharing) (same as prior session; new prototype is still too buggy to test from).
***

### 2.4 UxR Sprint: Week of 30 Oct
- 2 Participants
- Both "Somewhat Comfortable," older users
- Neither, existing SecureDrop Users
> <details><summary><b>Top Findings</b></summary>
> <p>-</p>
> <ul><li>Export wizard remains stumbly</li>
>   <ul><li>Unchanged message at top, odd</li>
>   <li>Absent functionality (in prototype) to execute pairing, confusing<li></ul>
> <li>Both know about 2FA (via banking apps)</li>
> <li>Both interpreted "Safe USB" drive well</li>
> <li>Both were unfamiliar with encryption, but guessed what it was well enough</li>
> <li>Slight confusion with mixed messaging/email paradigm</li>
> <ul><li>First user was entirely unable to find "Compose Reply to Benign Artichoke" block</li>
> <li>Graphic of paper airplane against 2-hue Qube, identified as 'unclear'</li>
> <li>No immediate action on this, tbd</li></ul></ul>
> <H2>Afterword:</H2>
> <ul><li>Good to include mention of "non-profit/foss" in intro-blurb to non-users</li>
> <li>Should develop a contingency plan for users with sloooooowwwwwww connections</li></ul>
> </details>
- [Discussion Guide w/ Prototype Links](https://docs.google.com/document/d/1o0-htRxQWcVbeXg_vS5NUqdggQtPdUruSDkAYz17CgI/edit?usp=sharing)
***

### 2.3 UxR sprint: Week of 24 Oct 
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

### 2.2 UxR Sprint: Week of 16 Oct
* 5 users, 3 newsrooms
* Focus on Online/Offline, Sign In, and overall comprehension of what's being looked at  
* Export & Save functionality, introduced with last participant
* [Invision prototype](https://projects.invisionapp.com/share/R8OODHKSWY3#/screens/326526193)
  * Note: at end of discussion guide below, nav-paths are outlined.
  * Primary updates to this prototype were addition of activity messaging and attach-USB wizard(ish)
* [Updated discussion guide](https://projects.invisionapp.com/share/R8OODHKSWY3#/screens/326526193)
* Prototype Updates
  * [x] Add toast messaging for [opening disp-VMs](https://drive.google.com/open?id=1xt4k_fdYS7OHoSNXp8OZmU1C6t_Oc-ia) and delete
  * [x] Refinements to Attach USB wizard(ish), including pings from OS wrt attached drive status
  * [x] Update ordering-by-chronology and mix-in responded-to messages in Beta screen
  * [ ] Add "Seen By" in Beta screen
  * [x] Update [available "Export" window ](https://drive.google.com/open?id=1tfjIBjdgIMecG3jdoJk2OPLhoErD3gnl) functionality
  * [x] Add Refresh-bar messaging wrt downloading/decrypting, and grey bars over preview text while things decrypt

**Running Themes Addressed*
- Problem: User expectations management remains incomplete
  - Iterative Solution: Add more toast messages where appropriate—confirm delete action, and what was deleted; confirm downloaded files?; when opening disposable VMs (see above), etc.
- Problem: Users confused with regards to what is encrypted/decrypted and downloaded, and when.
  - Iterative Solution: Update "Refresh" text throughout processes to better communicate to users what's going on and when
    - When downloading messages from server
    - When decrypting messages
    - Possibly to tweak "Last Refresh" details to include decryption/download language
  - Iterative Solution: To discuss with Jen, timing/lag wrt decrypting message text upon load—if it makes sense, will add grey-bars indicating activity where preview text should be in Sources List pane.
* Problem: Users confused by many things upon entering prototype; "I see read/unread but don't remember having seen those Sources before," when do I take files to the SVS, etc.
  - Iterative Solution: Update framing of prototype/session in script.
***

### 2.1 UxR Sprint: Week of 08 Oct
- **[Findings Report](https://docs.google.com/document/d/1oDm13LbyNSee1Fxf5kKr4HUApSkyslNhhIEc-LUXN6w/edit?usp=sharing)** (all testing to date, including from this sprint)
  - 2 users, same newsroom
  - [Invision prototype](https://invis.io/72OJI1R8DTF) _note: linked prototype includes file viewing/exporting functionality that was not shown or reviewed in research sessions_
    - Remove re-authentication when a user signs-in, goes offline, then goes back online
    - Updated read/unread pattern to load first-view upon sign-in with selected message being the most recent "Read," with all unreads shown above
    - Tweaked to language on files in all states
    - Tweaked language on offline/online banner to improve comprehension and actionability
- [Planning](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation-Testing:-2nd-Round-(Sept-Oct-2018)#checklist-21-iteration)
- [Research plan](https://docs.google.com/document/d/1ufhBrFfJNmyl6M2YUHqKJ46AK8F3QRNavWqIcQqwO1c/edit?usp=sharing)
- [Discussion guide & nav path outline](https://docs.google.com/document/d/1jG81SDJFcoGZn7k2FOqMUIoUxR81EtY8-aU8l76OKJc/edit?usp=sharing)
- [Invision prototype](https://invis.io/ZWOIRDBDVUM)
- Online location _(Erik's GMeet—links vary with participant invitations)_
***

### 2.0 UxR Sprint: Week of 01 Oct
> <details><summary>Findings & Action Items</summary>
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
> view; Erik's <a href="https://github.com/freedomofpress/securedrop-workstation/issues/153#issuecomment-425263554">ASCII sketch</a> for reference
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
>  <li>Include toast (transient notification) messaging—initially, for "Delete" flow, and with explicit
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
- [Research plan](https://docs.google.com/document/d/1ufhBrFfJNmyl6M2YUHqKJ46AK8F3QRNavWqIcQqwO1c/edit?usp=sharing)
- [Discussion guide & Nav Path Outline](https://docs.google.com/document/d/1y48OMiVdWHuPQIbLv8xNYQsLIYmfsFvVgdyKJ-zytn4/edit?usp=sharing)
- [Prototype](https://invis.io/WROF204HKT3)
- Online location _(Erik's GMeet—links vary with participant invitations)_
***

## Participant Recruiting
- Existing customers, Erik handling
- [Correspondence messaging](https://drive.google.com/open?id=1el2OGf0f0nq2KX1CeSLI_kR4eVuZt693y5wxwl7tO-A)

## Planning
### Checklist: 2.1 Iteration
- **Kickoff**
  - [x] Meet to revisit goals, methods, and timing
    - Shift goals for this iteration?
    - Things to do differently?
    - Different users to recruit?
- **Preparation Communication Train**
  - [x] New Moderator/Note-taker pairs? Anyone interested in observation?
  - [x] Schedule session blocks
  - [x] Outreach to prospective Participants
  - [x] Add new participants to spreadsheets
  - [x] GCal invites to Participants, Moderator(s), Note-taker(s), and optional Observer(s)
  - [x] Follow-up Moderator introduction email
- **Session Preparation**
  - [x] Updates to Research Plan?
  - [x] New Session Outline
  - [x] Update Discussion Guide
  - [x] New Materials Assembly (prototype, cards, etc)
  - [x] Internal meeting to communicate prototype updates & new interest points w/ pairs
  - [x] Per-user, customized/password-protected prototypes generated?
  - [x] Conduct sessions
  - [x] Post-session synthesis
- **Wrapping-Up**
  - [x] Complete findings/synthesis synopsis; post to wiki
  - [x] Compose dev/design action-items; share-out where appropriate (as GitHub Issue or in UxD wiki) 
  - [x] Post Template Prototype to wiki
  - [x] Post Discussion Guide, Research Plan, Session Outline to wiki
  - [x] Everything above: final artifacts attached here as links?
  - [x] Write/Send thank you notes to Participants
  - [ ] Get rid of this damn checklist
  - [ ] Present/debrief findings to team
  - [ ] Post findings to Gitter and Forums

### The Checklist: 2.0 Study
- **Kickoff**
  - [x] Create wiki page
  - [x] Meet to discuss goals, methods, and timing
    - One-off study, or a series?
    - Timing of synthesis/findings/iteration cycles
    - How many sessions per iteration: where will the value be?
- **Preparation Communication Train**
  - [x] Create Study Spreadsheet to track all participants
  - [x] Internal outreach to establish Moderator/Note-taker pairs, and to solicit interest in optional observers
  - [x] Schedule session blocks
  - [x] Initial outreach to prospective Participants
  - [x] GCal invites to Participants, Moderator(s), Note-taker(s), and optional Observer(s)
  - [x] Follow-up Moderator introduction email
- **Session Preparation**
  - [x] Create wiki page
  - [x] Begin Research Plan
  - [x] Begin Session Outline
  - [x] Begin Discussion Guide
  - [x] Begin Materials Assembly (prototype, cards, etc)
  - [x] Complete Plan & Outline
  - [x] Internal session dry-run
  - [x] Complete Discussion Guide + Template Prototype
  - [x] Per-user, customized/password-protected prototypes generated?
  - [x] Conduct sessions
  - [x] Post-session synthesis
- **Wrapping-Up**
  - [x] Complete findings/synthesis synopsis; post to wiki
  - [x] Compose dev/design action-items; share-out where appropriate (as GitHub Issue or in UxD wiki) 
  - [x] Post Template Prototype to wiki
  - [x] Post Discussion Guide, Research Plan, Session Outline to wiki
  - [x] Everything above: final artifacts attached here as links?
  - [x] Write/Send thank you notes to Participants
  - [ ] Get rid of this damn checklist
  - [ ] Present/debrief findings to team
  - [x] Post findings to Gitter and Forums