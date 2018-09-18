## Problem 
#### Current web-based Journalist experience is a cognitive Rube Goldberg gravel-patch.
Multi-touchpoint experience is confusing and time-involved. Dependence on the TAILS OS for USB sticks burdens users with TAILS usability issues, which have proven to not be trivial—despite respect and immense gratitude from '''''all''''' users for best-in-breed security benefits. 
<details>
  <summary>
    Et Cetera
  </summary>
  Time-on-task for each new check of SD by journalists within smaller news orgs imposes workflow burden that is speculated to cause source disengagement via subsequent infrequency of use by journalists; time-on-task for all users in newsrooms of all sizes, feels excessive.
</details>


## Solution: 
_Unified client-based GUI experience in Qubes OS, as alternative resource for Journalists_
By eliminating today's dependence on multiple hardware touchpoints and software context-shifts for simple task completion, journalists will be offered a more natural experience for browsing/reading correspondence abreast encryption/decryption needs.  
<details>
  <summary>Qubes!</summary>
The Qubes OS that overcomes today's hardware/software security requirements with multiple VMs on one laptop. Through Qubes users will also be able to view a fully decrypted "InBox," further normalizing their experience with Source correspondence against existing mental models of common email and messaging UI paradigms. 

Today's web UI will continue to exist, through at least the end of 2019.
</details>

## Solution Inputs
Evidence-based pain-points and user centered opportunity areas to address in solutions have been outlined in: 
* The [findings report](https://drive.google.com/open?id=1HCWU1LlhACt7nX1a02mZripq7539AAcXb1mf47C9MrM) from *__2018's Journalist Discovery interviews__*
* The [[findings report]] and [[workflow diagrams]] from '''2018's Newsroom Discovery interviews'''
* [[Loose findings]] from '''August 2018's Preliminary Journalist Workstation usability study'''.

**Additional inputs are from:**
* Erik/Jen's preliminary [https://drive.google.com/open?id=1DQEQp-0e6zN-pCPa0qqY-MGtmpc2SN5mzUsR4nEkpCQ User Stories spreadsheet]
* [https://github.com/freedomofpress/securedrop-workstation/issues/89 GitHub Issue discussion] re: Qubes GUI opportunities
* Not so much an "input" but more a "reference," a [https://drive.google.com/open?id=1zElTMzOmw6hBjUKt9RoS1zokQZpLRh-b collection of static screenshots] of existing and speculated messaging apps. Good to see how different variations on a theme can be executed, and more efficient than experimenting with a thousand things other people have already done.
----

#### 13 Sept: Research & Design Review 
* Research = Evidence = Informed Decisions. Quick-read findings = come one, come all! :)
** [https://drive.google.com/open?id=1HCWU1LlhACt7nX1a02mZripq7539AAcXb1mf47C9MrM Findings Report]  
** [https://drive.google.com/open?id=15ZQS1Z9ZnaFmes3B56nJeq_3Wkbo8B4WknslvRyri8Y Data Synthesis]
* [https://invis.io/27O1AEPXTGA Interactive wireframes] 
<details>
<summary>Feedback Notes</summary>
tbd
</details>

#### 11 Sept: Qubes Workflow Review
_NOTE: Yet to update the below w/ Erik's postmortem feedback after consulting with Jen_
Nina/Erik quickie call to validate Nina's takeaway assumptions from last week's intro to Qubes and the Alpha vision.
* Qubes/Client [https://drive.google.com/open?id=11VlZG1hcpzq5I8t-DpjxqpBcGCwIIz0Z Workflow Diagram]
<details>
<summary>Feedback Notes</summary>
<h4>Feedback Highlights:</h4>
<ul>
<li>Co-branding = nope; Source interface only, contextually relevant there
<li>Discussion re: user password management. To avoid "Post-It On Monitor" user hacks to poor usability w/ stringent security mandates, I'd like to recommend a password manager and 1-2 analog alternatives (and why they're recommended) as part of the install and/or training documentation.
</ul>
* Step #3
** Window branding is Qubes (Erik sent screenshot); password characters show as bullets
** 1 text entry field, a progress bar, no button.
** Some confusing text as attribution to Qubes tech partner; wd like to suggest a recommendation for them to consider as an alternative, citing prob/solution rationale.
** Boot/progress bar continues regardless of when user does Auth-01
* Step #4
** No actual button, user expected to just hit return. Would also like to include recommended messaging or button option in communication with Qubes team.
** Nope, Qubes has been booting the whole time
* Step #5
** Erik timed, ~15sec boot time
** Tasks should all be invisible on properly setup machine
* Step #6
** Also Qubes branded dialog; password characters shown as bullets
** No 2FA
* Step #8 
* "No VMs Running" not entirely true, but to the technically-oblivious details unimportant
* Yep, SD icon on desktop can automagically execute expected SD load steps
* Step #9; discussion ensued re: issues around multi-user/single-laptop client and assumptions around how a "Load client with decrypted data from last session" could work. Also discussed issues wrt needing internet connectivity to do SD app authentication; current assumption from Erik/Jen = flow would only have app needing to auth with server to download/decrypt. Can't store SD server password, locally. Tabled discussion for later, Erik to followup with Jen... meanwhile, Nina wireframing how a few different options can work, in click-thrus to review on Thursday.
</details>


==06 Sept: Wireframes Review==
Nina presented [https://drive.google.com/open?id=1x-ycb4uj5eqilGdmjNBNqRLmCS1nOfQg this PDF] and reviewed in person with Eric. 

'''Assumptions:'''
* Icons all rough/PoC only; no visual-design (typography, color, iconography) reflected in wireframes.
* Wireframes outline ideas for envisioned functional experience; not yet broken-out by release feasibility (so yes, assuming a few things shown are not MVP priority).
* Decryption/Encryption specifics and launch flow, unknown at time of drafting.
* Inclusion of ''taggging'' functionality in today or the future, unknown (was in discussion when I was last involved in the project in 2017).

'''Feedback Highlights:'''
Full notes from review, tbd [[here]].
* ''Triage'' a nice idea, but likely a cognitive burden for 90% of newsroom customers who don't have the volume to merit its value.
* ''Trash'' flow interesting, possible solution to issues already in discussion re: cold storage.
* Read/Unread bolding paradigm potentially confusing if applied to full team vs individual user
* Timestamp only on latest correspondence, as security measure
* Things needing consideration: server-sync, offline/online viewing, initial Qubes decryption flow.
* Erik shares hypothesis that today's spreadsheet logs a likely process hack to assist journalists track who communicated about what, given inability to see anything from Sources today via decryption/encryption flows; interested to probe on in further research.