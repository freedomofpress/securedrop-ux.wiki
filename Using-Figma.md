- [Getting Started](https://github.com/freedomofpress/securedrop-ux/wiki/Using-Figma#getting-started)
- [FAQ](https://github.com/freedomofpress/securedrop-ux/wiki/Using-Figma#FAQ)
- [Tutorial Videos](https://github.com/freedomofpress/securedrop-ux/wiki/Using-Figma#tutorials)
_(...including tips on how to translate Figma design files into the closest-to-intentions code, possible!)_

## Getting Started
Figma is a tool we use, for UX design and UX/dev collaboration. Please follow the below steps to get started
1. **Ask Erik to invite you to join the _SecureDrop_ project on Figma.** Check spam folders, yay!
2. Find the email, click on the thing in the email—it will take you to [Figma.com](http://www.figma.com) to create credentials + log in.
4. Once you're logged-in, your view should mimic the UI shown below.
<img width="1416" alt="FigmaOverview3" src="https://user-images.githubusercontent.com/8262612/153942980-470cc5ed-0883-4182-b856-52dc8744f342.png">
5. Custom [tutorial videos to navigating the SecureDrop Figma](https://github.com/freedomofpress/securedrop-ux/wiki/Using-Figma#tutorials) stuff, are at the bottom of the page—check 'em out as you have the time! There's also an [FAQ](https://github.com/freedomofpress/securedrop-ux/wiki/Using-Figma#FAQ) if you're slapping your forehead and just want a quick answer. Finally, there's the Figma channel in Slack (FPF internal) or Gitter!
6. If you're on a Qubes machine, getting **a Windows Template to run the Figma client** in a Windows qube, is recommended. Figma's UI is mostly identical between the web and the client versions—just, the client version has tabs which make navigating multiple files _much_ easier.
7. If so inclined to actually play around with things in Figma, that will require a paid "editor" seat. The cost is $15/mo per editor, just ask Erik and he'll likely be down to add you for a month (or longer if you make use of it). _Designer here coughs and adds, the more developers using Figma as editors, the merrier!_


## FAQ
**Q:** **This is great! How can I provide feedback to works in progress?**
<br/><b>A:</b> Hooray! Click on the speech-bubble UI widget in the top bar, and leave a comment. If you @ whomever's attention you want, they'll get a notification; however you cannot "@" someone who's not already an "editor" (ie: paid seat). 

**Q:** **How can I edit what shows in a file's Thumbnail?**
<br/><b>A:</b> Each file will have a "Page" within it, called THUMBNAIL (yep, in all caps!) at the top of the list of pages, in the upper-left of the UI when viewing the file. Click there, and read the _wealth_ of pink instructions (because yes, I know everybody _loves_ my wealth of pink annotations).

**Q:** **I find the comments hard to follow—halp?**
<br/><b>A:</b> It's not just you—they kinda are! Some tips: Whenever there's a red-dot on the speech bubble on left of the top-bar, you have unseen comments. Likewise, new comments are always shown at the bottom of a thread. So, you kinda have to hunt for them. Look for the red dots. When there's a red dot at the top of the far right panel or on the bubble at the top left, you have unseen comments. Each comment thread is numbered, too—so the big numbers next to the dots, are those numbers. Not the number of comments on each thread.<details><summary>Check it out...</summary>
<br/>
Comment `#3` and `#5` are shown, below. Comment `#5` has one reply, and Comment `#3` has three replies. Comments with comments, it confusing! <br/>
<img width="300" align="top" alt="you got comments" src="https://user-images.githubusercontent.com/8262612/140657300-015fff4d-21f0-4e7d-bc68-baa223ff1f60.png">
<img width="400" align="top" alt="comments thread" src="https://user-images.githubusercontent.com/8262612/140658708-813d2475-15c2-4186-b255-ab63a9835ec1.png">


**Q:** **I can't find any of the editing controls.**
<br/><b>A:</b> If you clicked on a link in an issue, or for a prototype, and it looks like the below—you're only looking at the prototype. Log in as explained above, and you will see the SecureDrop project.
![FigmaProto](https://user-images.githubusercontent.com/8262612/140418594-cf8c60b7-27b1-4ada-9fab-7529f6ec4575.png)


**Q:** **I still can't find any of the editing controls!**
<br/><b>A:</b> When you're logged in they should be to the far right in a column. 
<details><summary>Check it out...</summary>
In the far right column there is a big 'ol panel. It has 3 tabs at the top, "Design," "Prototype," and "Inspect."
If you need to troubleshoot a prototype, look at things with the "Prototype" tab selected.
If you want to edit text or make new shapes or change colors and stuff, have the "Design" tab selected.
If you're looking for CSS values or measurements, have the "Inspection" tab selected. 
<img width="1384" alt="Screen Shot 2021-11-04 at 2 19 33 PM" src="https://user-images.githubusercontent.com/8262612/140422106-2e084a77-2d2d-478b-98a6-c019bd146c26.png">
<img width="1431" alt="Screen Shot 2021-11-04 at 2 20 13 PM" src="https://user-images.githubusercontent.com/8262612/140422110-7f9346b5-3c52-4b41-8214-775b0bd5f63d.png">
<img width="1431" alt="Screen Shot 2021-11-04 at 2 20 33 PM" src="https://user-images.githubusercontent.com/8262612/140422114-5e1ef5dc-69a6-40c6-b08a-459516abd46e.png">
</details>

**Q:** **How can I get back to that groovy picker page with all the SecureDrop projects on it?**
<br/><b>A:</b> Navigating Figma's web UI can be a bit of a bear with some high level things. Hoping they get a Linux client, soon. (sighs) see screenshot, below; find the Figma "F" in the top left, click on it, and navigate "Back To Files." 

If you're on Qubes, get a Windows Template and install the Windoze client if this really bugs ya. The client experience offers tabs w/in the client, including an omnipresent files browser tab. 

<img width="746" alt="Screen Shot 2021-11-04 at 2 18 20 PM" src="https://user-images.githubusercontent.com/8262612/140422098-03401af7-4be8-4737-9112-d9284dab283a.png">

**Q:** **I need a color value, but I see that the color of an object is created with an opacity value or other filter put onto a standardized color—help?**
<br/><b>A:</b> No worries! Create a new shape anywhere, and go to assign it a Fill color—not from the SD Color library (click the chain-link icon next to the library color's name, if it shows one). In the top-left of the color picker should be an eyedropper tool. Click the eyedropper atop the value you'd like to get a straight hex for—and it will fill your new shape, with that value. TL;DR, designers should do this for you, but we don't always catch everything or have the luxury of time—so if the designer has gone snowboarding or fishing, this is how they'd do it.

**Q:** **How can I fix the prototype on a "Fresh Sketch Import" file?**
<br/><b>A:</b> All of the Invision prototypes were made from Sketch, using a 3rd party tool (Craft). Unfortunately, the Craft-managed interactivity did not get imported into Figma, with the core Sketch files. Additionally, many of the Sketch native text objects seem to break when Figma imports files. An easy thing to fix, but you have to go through each screen one-by-one and re-set a number of values, to fix. Hence, the "Fresh Sketch Import" label. 

**Q:** **What are the pages called "Symbols" for?**
<br/><b>A:</b> Symbols are how Sketch did what Figma calls Components; but without interactivity. When files are directly imported, many of the child-objects of Symbols will sill link to their Components on that page. Because it doesn't make sense to store all Components for an in-progress file on a separate page, that is not a common Figma practice—but the pages on files originally created in Sketch, remain.

## Tutorials!
The below videos are being created by Nina, as ~5-20min videos to learn from. If videos already exist in the Figma community that accurately reflect how we're doing things, I'll put them there, too! Sorry, they'd each be a lot shorter if I were a pro at doing learning materials. 

### Videos
- **[SecureDrop UX in Figma](https://drive.google.com/file/d/1Iq3ue5qsgrM4j37BarLuE_HiVqP5_4y6/view?usp=sharing)** (10:27)
  - _Need to find a specific thing? Start here!_
  - How Files are organized
  - How Pages are organized within each File 
  - High-level navigating the Figma's UI in the browser
- **[_Design_ vs _Prototype_ Files](https://drive.google.com/file/d/1xhj68AXMhmU8EiJyB1I-ioBJ-OSL2P-p/view?usp=sharing)** (7:51)
  - Why's it matter?
    - Ya work with and grab assets from one, and click-through to experience what a user might, in the other!
  - How to navigate each
  - How to re-size prototypes (and more generally, how to use the Figma UI in prototypes)
  - Figma does not do sound, nor cursor/Tab keyboard clicks... but can demonstrate keyboard shortcuts and mouse actions. 
- **[Cutting Art](https://drive.google.com/file/d/1dXrs9kIpETdosq3SDEZstBwi3unMyVyy/view?usp=sharing)** (10:16)
  - How to find the correct art to create needed assets from
  - How to export PNGs, SVGs in Figma
  - Don't forget! Cut those PNGs at 300% their 100% size, to factor-in high pixel-density displays
  - Need to re-watch to literally just find the export functionality? It's at the 7:40 mark. :)
- **[Components](https://drive.google.com/file/d/14ZbtWhXDejrzDZHlCkI4j1JLhNfYraBU/view?usp=sharing)** (22:24)
  - _NOTE: Audio is terrible. Will re-record and update link at some point._
  - How centralized design assets for SecureDrop exist in our Figmaverse
  - How _Components_ are organized into _Variants_ with Figma, for interactive states
  - Making Components
    - IMPORTANT: for text overrides to persist across states, the same text-object needs to be used across all variants; so, you cannot cut-and-paste other text elements into variants after they've been created, and expect those pasted text objects to change, too. 
  - When to use one-off vs a centralized Components
    - Forgot to mention in tutorial: change a thing in a component, the change persists across all instances. _That_ is why sometimes sketching with temporary/one-off components can be helpful!
    - So, good for iterating upon a thing that repeats a lot on a page or across pages in a prototype.
    - When centralized components change, then all of those changes automagically persist across all prototypes using the edited Component.
  - Introduction to SecureDrop Design System
- **[Make a Sandbox page & go to town!](https://drive.google.com/file/d/18lkmYsU8wbdoqWVCXAeuMpf887Bd5wiM/view?usp=sharing)** (21:28)
  - This is good! You will learn and get ideas. :)
  - How to create "sandbox" files w/o messing-up a prototype (first 5min)
  - How to work with Components in an isolated sandbox (~10-15min marks)
- **Getting Specs For Code, From Figma** (tbd)
  - Pixel specs for placement of objects against each other
    - How big an object should be; padding, etc.
  - Font size, weight, character/letter spacing, line height
    - _note: yeah, font management in Figma is irritating; how to reconcile font conflicts/issues_
  - Color: sometimes a value comes from transparency of a layer, other times it's a named color from the design system, other times it's a unique hex
  - Additional Reading
    - "Design" grids and CSS grids are very different; learning how, will help developers interpret a designer's intent, more than almost any other skill. No, none of us ever talk with the nomenclature these articles offer, we just speak to "grids" as systems, and "columns" as content objects with "gutters" the space between columns. [UXPlanet article](https://uxplanet.org/grids-in-graphic-design-a-quick-history-and-5-top-tips-29c8c0650d18) · [Thinking With Type article](http://thinkingwithtype.com/grid/#topbar)
- _**"I want to see how it'll work!"**_ (tbd)
  - Getting to Prototypes from Design Files


***

_General Aside:_ UX practitioners are not keepers of some guarded skill or mystical talent. Design is a _craft_, no different from engineering; it takes years of practicing a craft to do it well and in an informed fashion. Yet everybody is also a designer, in practice. Small decisions in our everyday work vs focused practice. 

In an open project ecosystem, we each respect our colleagues whose craft of practice is different from our own, while also embracing the paradigm that our sandboxes are always open for others from outside our own disciplines to come over and play, outside their regularly practiced craft. At the end of the day all of our work is stronger and everybody has more fun, when that happens. 

Some perspectives are needed from non-practitioners of each craft to push that craft's boundaries, and some perspectives are needed from skilled practitioners. Nobody is an "expert;" only "skilled practitioners" and "enthusiasts," whom at the end of the day all come together to build project together as makers. Respect & reciprocity in balance. :)



