Who are the humans that use, make, maintain, or try and acquire
SecureDrop?

[Service Design](https://en.wikipedia.org/wiki/Service_design) is the
discipline of looking at *allthethings* people encounter in a task, that
multiple systems coming together make possible. Making a doctor's
appointment, riding a bus, and parking your car in a garage, are three
commonly studied service design experiences. 

"Front Stage" and "Backstage" are terms that speak to user roles in service experiences.

<details>

<summary>How does this apply to SecureDrop & who uses it?</summary>
<br/>
B2B2C ecosystems (what SecureDrop is—though also free and open source!) are spoken to as having "front-stage" users and "backstage" users in their service experiences; the customer's customers are "front stage" users, and the customers themselves are "backstage" users of software systems. The complete experience—documentation, landing page, servers, Redmine, thumb drives and laptops—is qualified as a "service experience." As such, speaking to SecureDrop touchpoints in these terms, can center how we think about SecureDrop stuff more on the humans, and less on the code. Which is hard, when so many humans need to work so hard on just the code, to make SecureDrop possible!

SecureDrop is a whistleblower submission system run by organizations to solicit, respond to, and to manage anonymous submissions of documents
and/or messages from individuals referred to as *Sources*. In service design terms, the Source experience is considered the *font-stage* experience. Organizations of course then want to _do something_ with what Sources send to them. That is where the Backstage part of Service Design comes in.

Within each organization hosting an instance of SecureDrop there may be one or more individuals engaged with SecureDrop on the Backstage side of things, in the following roles: *Advocate*, *Installer*, *SD Admin*, *SD Journalist,* and *Journalism team*.

Unfortunately, FOSS has yet to make itself known in the Service Design realm—so maker communities are not spoken to in any of the publicly available stuff on Service Design. The **SD Community** is who makes SecureDrop, in the following roles: *Auditor*, *Developer*, *Maintainer*, *Tester*, *Designer*, *Design Researcher*, *Translator*, or *Project Manager*. Each release also has assigned to it a *Release Manger*, *Translation Manager*, and *QA Manager*. Roles may be endeavored by a volunteer, FPF staff or FPF contractors.
</details> 

## All SecureDrop Users
SecureDrop is a whistle-blowing submission system, uniquely designed to thwart the most capable of adversaries. The original team that designed SecureDrop and today's maintainers, are aware that this design prohibits many from adopting it. So: [by design](https://docs.securedrop.org/en/latest/threat_model/threat_model.html), it is both exclusionary and specific. Yet within that specific subset of targeted users, we seek to be as inclusive and needs-meeting as possible. 

For UX, the primary impact of that targeting means that **folks in the [Global South](https://en.wikipedia.org/wiki/Global_North_and_Global_South) and folks vulnerable to individuals lacking social/financial power, or vulnerable to _general_ social ills (versus a single powerful adversary), are not folks SecureDrop is built to serve. **

<details>

<summary>Why is that?</summary>
<br/>SecureDrop requires the Tor Network to safely operate anywhere—and it is not recommended to be adopted in countries that see fewer than 10,000 average daily users on the Tor network. That one factor alone, has SecureDrop rarely used in Global South newsrooms and NGOs. Likewise, in newsrooms or NGOs without the monetary resources to maintain their own server stack, a Linux and CLI-intensive maintenance experience, and either two laptops with 7 USB sticks or one very fancy Linux laptop, are better served using Global Leaks. Why doesn't SD just lower its guard and make the technical compromises GlobalLeaks has? Because that would reduce its hardening, and make it easier for government intelligence agencies and Black Cube type private security firms, to break into. SecureDrop was built specifically to protect folks seeking to expose the abusive governments, suppressors of democracy, and [Harvey Weinsteins](https://www.newyorker.com/news/annals-of-espionage/the-black-cube-chronicles-the-private-investigators) of the world. 
</details>

## Front-stage (Source) Users
For personas themselves, are examples of<details>
<summary>real-life whisttle-blowers;</summary>
<br/>This is the one time in my own many-years-long career, that I'd like to advocate for using examples of real humans—because those real humans faced real risks, and had more "real" nuance behind their capabilities and needs, than any persona we could create. My one caveat, would be to not use whistleblowers whose cases are recent, pre-trial, or mid/pre-sentence. This would include Reality Winner, Terry Albury, and anybody else—except for Ed. Because we always compare everything against what we think of Ed's skills.</details>and not the standard composite-persona used in UX. 
  - [Whistleblowers from history](https://www.figma.com/proto/kZA5dy5k3DuNHBDpiHG8b8/Whistleblowers-(2019)?page-id=0%3A1&node-id=0%3A2&viewport=348%2C48%2C0.3&scaling=min-zoom&starting-point-node-id=0%3A2)
  - [Source User Profiles (below) PDF](https://drive.google.com/open?id=1mdbXFtLmRo_ee7RLGhoyAgfroLBc56Rv)
  - [Source Persona: Karen](https://drive.google.com/open?id=1OeVT5_iiwVROHnjkF8gNxlui2zottLQr)
  - [Who Are Whistleblowers?](https://www.figma.com/proto/HV6GlTtiWKNF4VSvswFTuB/Whistleblowers-Masonry?page-id=0%3A1&node-id=0%3A2&viewport=402%2C48%2C0.29&scaling=min-zoom&starting-point-node-id=0%3A2) masonry page created for SI research
  - [Source Research Preso](https://drive.google.com/open?id=1cBsLkW1wTGV5KTvJD2ST8yRrVET4Lw37)
![SDpersonas022](https://user-images.githubusercontent.com/8262612/142741585-6c8062b1-099b-4f91-ad1d-e7e24cb7e46f.png)

## Backstage (Newsroom) Users
![BackstageSD](https://user-images.githubusercontent.com/8262612/142741345-229bc8b6-1cf0-42bc-adbf-89098742b36b.png)
  - [Backstage User Profiles](https://drive.google.com/open?id=1mdbXFtLmRo_ee7RLGhoyAgfroLBc56Rv)
  - Journalists (persona tbd)
  - Admins (persona tbd)
  - Installer (persona tbd)
  - Advocate (persona tbd)

### Reference Materials

  - [SPJ's Whistleblower
    Project](https://www.spj.org/whistleblower/whistleblowers.asp)
  - [Wikipedia "Whistleblowers"
    page](https://en.wikipedia.org/wiki/List_of_whistleblowers)
  - [ICIJ's FAQ Whistleblowers
    page](https://www.icij.org/blog/2018/07/what-is-a-whistleblower-and-other-faqs-about-whistleblowers/)
  - [Private law firm's
    FAQ](https://www.bafirm.com/practice-areas/qui-tam-litigation/qui-tam-frequently-asked-questions/who-are-whistleblowers/)
  - ["Meet the Whistleblowers" wb.org
    page](https://www.whistleblowers.org/members_categories/meet-whistleblowers/)