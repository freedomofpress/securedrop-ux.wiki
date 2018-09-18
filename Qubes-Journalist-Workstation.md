## Problem 
#### Current web-based Journalist experience is overly complicated and time-intensive.
Multi-touchpoint experience is confusing and time-involved. Dependence on the TAILS OS for USB sticks burdens users with TAILS usability issues, which have proven to not be trivial—despite respect and immense gratitude from *__all__* users for best-in-breed security benefits. 

Time-on-task for each new check of SD by journalists within smaller news orgs imposes workflow burden that is speculated to influence source disengagement via subsequent infrequency of use by journalists; time-on-task for all users in newsrooms of all sizes, feels excessive. Current architectyure's encryption needs additionally block viewing of contextually relevant metadata, hypothesized to force the creation a manual-spreadsheet "log" to overcome.

## Solution 
#### Unified client-based GUI experience in [Qubes OS](https://www.qubes-os.org/getting-started/) that will require only one laptop—no separate boot USBs—as an alternative resource for newsrooms & ournalists.
Through use of the QubesOS and its Virtual Machine goodness, today's dependence on multiple hardware touchpoints and software context-shifts each unique task will be eliminated to offer a more natural correspondence experience for our non-technical end users. Within a VM journalists will be able browse, read, and manage Source submissions in a client app that matches common mental models for messaging. 

Documents will be a click away from being viewed in a [Qubes' Dispoable VM window](https://www.qubes-os.org/doc/dispvm/), and the "Open Document" interaction pattern will seamlessly decrypt docs—additionally relieving that cognitive burden from users. Today's web UI will continue to exist, through at least the end of 2019. Should users desire to keep maintaining a spreadsheet log, that can also be done through a different VM on the same laptop, and with cut-and-paste.
<details>
  <summary>Qubes!</summary>
The Qubes OS that overcomes today's hardware/software security requirements with multiple VMs on one laptop. Through Qubes users will also be able to view a fully decrypted "InBox," further normalizing their experience with Source correspondence against existing mental models of common email and messaging UI paradigms. 
</details>

## Input Sources
Evidence-based pain-points and user centered opportunity areas to address in solutions have been outlined in: 
* The [findings report](https://drive.google.com/open?id=1HCWU1LlhACt7nX1a02mZripq7539AAcXb1mf47C9MrM) from *__2018's Journalist Discovery interviews__*
* Findings report (tbd) and workflow diagrams (tbd) from *__2018's Newsroom Discovery interviews__*
* Loose findings (tbd) from *__August 2018's Preliminary Journalist Workstation usability study__*.

Team generated docs to track feature prioritization and general discussion/ideation:
* Erik/Jen's preliminary [User Stories spreadsheet](https://drive.google.com/open?id=1DQEQp-0e6zN-pCPa0qqY-MGtmpc2SN5mzUsR4nEkpCQ).
* [GitHub Issue discussion](https://github.com/freedomofpress/securedrop-workstation/issues/89) re: Qubes GUI opportunities
* As general *reference* a [collection of static screenshots](https://drive.google.com/open?id=1zElTMzOmw6hBjUKt9RoS1zokQZpLRh-b) of existing and speculated messaging apps. Good to see how different variations on a theme can be executed, and more efficient than experimenting with a thousand things other people have already done.
***

#### 13 Sept: Research & Design Review 
* Research = Evidence = Informed Decisions. Quick-read findings = come one, come all! :)
  * [Findings Report](https://drive.google.com/open?id=1HCWU1LlhACt7nX1a02mZripq7539AAcXb1mf47C9MrM)  
  * [Data Synthesis](https://drive.google.com/open?id=15ZQS1Z9ZnaFmes3B56nJeq_3Wkbo8B4WknslvRyri8Y)
* [Interactive wireframes](https://invis.io/27O1AEPXTGA) 

> <details> 
> <summary>Feedback Notes</summary>
> tbd
> </details>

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

<details>
<summary>Feedback Highlights</summary>
<ul>
<li>_Triage_ a nice idea, but likely a cognitive burden for 90% of newsroom customers who don't have the volume to merit its value.
<li>_Trash_ flow interesting, possible solution to issues already in discussion re: cold storage.
<li>Read/Unread bolding paradigm potentially confusing if applied to full team vs individual user
<li>Timestamp only on latest correspondence, as security measure
<li>Things needing consideration: server-sync, offline/online viewing, initial Qubes decryption flow.
<li>Erik shares hypothesis that today's spreadsheet logs a likely process hack to assist journalists track who communicated about what, given inability to see anything from Sources today via decryption/encryption flows; interested to probe on in further research.
<ul>