## All SecureDrop Users
SecureDrop is a whistle-blowing submission system, uniquely designed to thwart the most capable of adversaries. The original team that designed SecureDrop (and today's maintainers) are aware that this design prohibits many organizations from adopting it. Other systems without SD's rigid hardening, such as [GlobalLeaks](https://www.globaleaks.org/), are reasonable alternatives. However, [dozens of NGOs and media organizations](https://securedrop.org/directory/) still use and depend upon SecureDrop—so it is far from lacking in active users—and, its active users are assumed to be of a higher threat-profile (higher stakes in whistleblowing) than GlobalLeaks users. 

Per the above: [by design](https://docs.securedrop.org/en/latest/threat_model/threat_model.html), SecureDrop is both exclusionary and specific. Yet within that specific subset of targeted users, we seek to be as inclusive and needs-meeting as possible. 

For UX, the primary impact of that targeting means that folks **in the [Global South](https://en.wikipedia.org/wiki/Global_North_and_Global_South) and folks vulnerable to individuals lacking social/financial power, or vulnerable to _general_ social ills (versus a single powerful adversary), are not folks SecureDrop is built to serve.** For the folks SD is built to serve, technology limitations that are a part of SD's hardening—such as no javascript for Sources—make usable design a challenge. But a worthy one, so dig in!

<details>

<summary>Why these limitations?</summary>
<br/><p>SecureDrop requires the Tor Network to safely operate anywhere—and it is not recommended to be adopted in countries that see fewer than 10,000 average daily users on the Tor network. That one factor alone, has SecureDrop rarely used in Global South newsrooms and NGOs. Likewise, in newsrooms or NGOs without the monetary resources to maintain their own server stack, a Linux and CLI-intensive maintenance experience, and either two laptops with 7 USB sticks or one very fancy Linux laptop—those folks are simply better served using the much easier to maintain GlobalLeaks system.</p><p>Why doesn't SD just lower its guard and make the technical compromises GlobalLeaks has? Because that would reduce its hardening, and make it easier for government intelligence agencies and Black Cube type private security firms, to either break into SecureDrop systems, or to find traces of SecureDrop access on other computers. SecureDrop was built specifically to protect folks seeking to expose the abusive governments, suppressors of democracy, and the <a href="https://www.newyorker.com/news/annals-of-espionage/the-black-cube-chronicles-the-private-investigators">Harvey Weinsteins</a> or <a href="https://en.wikipedia.org/wiki/Kerr-McGee#Karen_Silkwood">Kerr-Mcgee's</a> of the world.</p> 
</details>

## Front-stage (Source) Users
For personas themselves, we use examples of real-life whistle-blowers. Because SecureDrop's central system-design is around adversary capabilities, notable whistleblowers from history—folks with with specific capabilities, liabilities, tolerance for risks, and consequences of failure against their specific adversaries, and use needs—have been picked and prioritized.
<details><summary>Source users prioritized in SecureDrop development (ux + tech)</summary>
<p>Whistleblowers are not a monolith. Ed Snowden and <a href="https://en.wikipedia.org/wiki/Karen_Silkwood">Karen Silkwood</a> both faced very different adversaries, and had very different levels of comfort with and access to technology. While Karen was killed in 1974, her "persona" still holds true with helping us think about today's users; a single, working mom and union organizer, wanting to expose improprieties of her employer—a Fortune 1000 energy company (so: not, not a State level adversary, but a very powerful one—and one highly motivated to keep a whistleblower quiet). No college education, and the Karen Silkwood of modern times would likely only have a light familiarity with consumer-friendly technology—and only what she'd need to manage her finances and keep in touch with her kids when they're at school or with friends. She was aware of her employer's motivation to keep her quiet, yet likely unaware of surveillance technologies available to them or the extent they'd be willing to go to silence her.<p></p> While FPF tends not to geek-out on non-State actors, private actors are still capable of death, injury, and gross reputational damage (see <a href="https://www.newyorker.com/news/annals-of-espionage/the-black-cube-chronicles-the-private-investigators">Black Cube + Harvey Weinstein</a>); and that is more than likely a reality that mentally-stable whistleblowers <i>feel</i> far more existentially, than rationally. That matters. Likewise, a not-insignificant number of (likely) unstable individuals have been reported by customers to often make use of SecureDrop as their outlet to share what is urgent in their minds. User research to date has about ~80% of SecureDrop's use among customers, to be from these unstable folks.</p>

<p>For design choices made with SecureDrop, it's important to prioritize <b>who we're shaping our product to serve: the Ed Snowdens, the Karen Silkwoods, the Frances Haugens—who?</b> While SecureDrop's threat model has optimized the technology of SecureDrop for whistleblowers facing threats from State actors, the fear of private actors—rational or irrational—will likely have many folks still choosing SecureDrop when available, simply because "it's the safest." Likewise, are there design choices that could be made to help discourage or deter <a href="https://www.wired.com/story/mind-games-the-tortured-lives-of-targeted-individuals/">targeted individuals</a>, folks reporting local news tips, or other unstable folks looking for an outlet?</p><p>The user profiles developed to date, factor in a number of data points to address all of these concerns. Pls <a href="https://github.com/freedomofpress/securedrop-ux/wiki/Users#front-stage-source-users">visit the SecureDrop Users page</a> to learn more—and do get noisy as a team, to get folks to prioritize <em>who</em> changes to SecureDrop are intended to serve, and how/why the service is hypothesized (or validated in testing)!</p></details>

  - [Whistleblowers from history](https://www.figma.com/proto/kZA5dy5k3DuNHBDpiHG8b8/Whistleblowers-(2019)?page-id=0%3A1&node-id=0%3A2&viewport=348%2C48%2C0.3&scaling=min-zoom&starting-point-node-id=0%3A2)
  - [Source User Profiles (below) PDF](https://drive.google.com/open?id=1mdbXFtLmRo_ee7RLGhoyAgfroLBc56Rv)
  - [Source Persona: Karen](https://drive.google.com/open?id=1OeVT5_iiwVROHnjkF8gNxlui2zottLQr)
  - [Source Research Preso](https://drive.google.com/open?id=1cBsLkW1wTGV5KTvJD2ST8yRrVET4Lw37)

![SDpersonas022](https://user-images.githubusercontent.com/8262612/142741585-6c8062b1-099b-4f91-ad1d-e7e24cb7e46f.png)

#### Profiles framework considerations
- Position w/in power-structure their whistleblowing challenges
- Situational motivation for whistleblowing
- Risk tolerance
- Motivation for enduring that risk
- Technical capabilities

#### Sources SD desires to support in differing degrees
- Technical Public Servant
- Non-Technical Public Servant
- Non-management worker
- Industry Gatekeeper (management worker)
- Industry Underdog (small biz owner)
- Celebrity Sexual Assault Survivor

#### Sources SD desires to Discourage
- Misdirected source
- Recent crime victim
- Targeted Individuals
- "Tinfoil Hat" source

#### Sources to neither encourage or discourage
- Social Justice Warriors 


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