# UX Design meeting

## Topic

The journalist SecureDrop (SD) workflow, review previous GH issues.

## Date/time

16 March 2018

## Videocall link

[https://meet.jit.si/bernard-tyers](https://meet.jit.si/bernard-tyers)

### Useful links

* [UX Wiki](https://lab.securedrop.club/main/ux/wikis/home)
* Forum conversations:
  * [UX category](https://forum.securedrop.club/c/ux)
  * [ SecureDrop simplification](https://forum.securedrop.club/t/securedrop-simplification-take-2/490)
* Github issues
  * [1550 - proposing retirement of Shared Inbox](https://github.com/freedomofpress/securedrop/issues/1550)
  * [1488 - create *per user* vs. per newsroom individual message starring](https://github.com/freedomofpress/securedrop/issues/1488)
  * [98 - Allow sources contact specific journalists](https://github.com/freedomofpress/securedrop/issues/98)
  * [1356 - Allow sources to choose specific destinations for their submissions](https://github.com/freedomofpress/securedrop/issues/1356)
  * [1489 - Conversation history in the Secure Viewing Station](https://github.com/freedomofpress/securedrop/issues/1489)
  * [2803 - Daily "submission received in the past 24h" email alert to journalists](https://github.com/freedomofpress/securedrop/issues/2803)

### Useful background Information

* [@eloquence's Gitter thread on reviewing GH issues](https://gitter.im/freedomofpress/securedrop?at=5aa9c91827c509a77463c42f)

* [@eloquence's Gitter discussion thread on previous development on workflow](https://gitter.im/freedomofpress/securedrop?at=5aa9ca40f3f6d24c68774d8d)

* [@conorsch's Gitter discussion thread on workstation workflow, and journalist UI update](https://gitter.im/freedomofpress/securedrop?at=5aa9c9a6f3f6d24c68774bf3)

## Goal

To have a systematic conversation about how we want to support the common use case of multiple journalists.

## Meeting notes

From a brief meeting with @eloquence, @ei8fdb, @dachary, @belenbarrospena:

The current SD shared message inbox model for journalists to receive submission breaks down when more than 1 journalist is using the instance.

At the moment the SD development team have a limited view of journalist workflow - how they co-ordinate their work, how they assign submissions, who is reasonable for what submission.

There is also an assumption (which I think is a very valid assumption) that it would be useful to provide sources with a way to preassign submissions to certain journalists:

- assign a submission to certain journalist(s)
- assign a submission to a certain category to be picked up by assigned journalist(s)

## Next steps

The assignment workflow development had been done, but due to some unknown reason was de-merged.

@dachary is going to do some "technical archaeology" to see why this was backed out.

@eloquence will discuss with us next week (22/23rd March) the outcome of a workflow meeting.

## UX comment

This is a very common usability problem - the use of a shared email Inbox to allow multiple users do their work. 

The Inbox metaphor works best when 1 person has access to it. They create their workflow - manage message status, importance, where an individual message is in it's life. They've done the work so they how "where everything is"?

The metaphor breaks down when more than 1 person has access to it - is this message new?, who has worked on it?

This requires the metaphor to be fliexible and malleable. In less security sensitive environments people will:

* construct coping mechanisms
    - filing e-mails in specific folders
    - putting specific information into subject lines
    - e-mails are colour coded/tagged to track case handling

In the case of SD "the usual" helpful UI notifications aren't there - each message looks unique, is encrypted, by simple glance you can't tell if they are connected, different etc. 

## UX next steps 

Because users are required to use the shared Inbox metaphor, we need to understand their workflows, identify the biggest issues, and provide them with a flexible workflow.

We will not be able to create unique workflows for all cases - this is not possible. 

Here's what we propose:

1. conduct a usability expert (or heuristic) evaluation of the current interface. This will give us **good assumptions** (not direct user evidence) of notifications, workflow needs.

2. map the current journlit workflow

3. identify 5-6 users who check SD inbox regularly

4. do a short focused interview with them to understand (in detail!) their workflow on submission management, and what they expect from the UI

5. based on the research (1-3) above create **simple paper based** prototypes of different designs. These designs should be created with contributor input - to make sure they are technically achievable.

6. go back to those users previously interviewed and test the prototypes.

