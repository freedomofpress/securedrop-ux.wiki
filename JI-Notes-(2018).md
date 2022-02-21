# Introduction

The journalist interface (JI) is the UI from which journalists download encrypted submissions, onto a "Transfer" stick. They are then opened on the SVS, Secure Viewing Station.

The below page was created by a developer, participating in a community effort to improve SD's usability in 2018. 

# Description

* The journalist accesses a web interface which is only accessible as a .onion service
* The web interface implements a webmail like interface, [introduced in 2011](https://github.com/freedomofpress/securedrop/commits/8b1b3580137a57c76f27a9c90101926255da2b5b)
* All documents and messages are encrypted and cannot be read from the web interface, the journalists must download them, copy them to the airgap workstation that has the private key to decrypt them

# The backlog, what was done and what is in progress

Over the years, a number of improvements were implemented for the journalist interface and some of them were suggested but not acted upon, or left in a draft state implementation that could be resumed. Late 2017 all issues have been labeled and issues with no labels are labeled on a weekly basis:

* [journalist experience](https://github.com/freedomofpress/securedrop/issues?q=is%3Aopen+is%3Aissue+label%3A%22goals%3A+journalist+experience%22)
* [journalist interface](https://github.com/freedomofpress/securedrop/issues?q=is%3Aopen+is%3Aissue+label%3Ajournalist_interface)

To get a better view of the current state of our work and what was accomplished in the past year, issues and pull request were sorted below. Note that the **Admin** interface, although part of the journalist interface from a technical point of view is not meant to be used by journalists and is left out.

## Implemented workflow improvements after 2016

* [Force journalists to use diceware passwords](https://github.com/freedomofpress/securedrop/pull/1509) (2017)
* [Add unread submission icon and select all unread button to submission view](https://github.com/freedomofpress/securedrop/issues/1353) (2017)
* [Fix button inconsistencies](https://github.com/freedomofpress/securedrop/pull/1665) (2017)

## Proposed workflow improvements

* [proposing retirement of Shared Inbox](https://github.com/freedomofpress/securedrop/issues/1550) (2017)
* [create *per user* vs. per newsroom individual message starring](https://github.com/freedomofpress/securedrop/issues/1488) (2016)
* [Allow sources contact specific journalists](https://github.com/freedomofpress/securedrop/issues/98) (2013)
* [Allow sources to choose specific destinations for their submissions](https://github.com/freedomofpress/securedrop/issues/1356) (2016)
* [Submission categories] (https://github.com/freedomofpress/securedrop/issues/1170) (2015)
* [1Conversation history in the Secure Viewing Station](https://github.com/freedomofpress/securedrop/issues/1489) (2016)
* [Recommended 0.4 JOURNALIST UI fixes](https://github.com/freedomofpress/securedrop/issues/1540) (2017)
* [Assign journalists to specific sources](https://github.com/freedomofpress/securedrop/issues/1355) was [implemented](https://github.com/freedomofpress/securedrop/pull/1359) in 2016 and [withdrawn](https://github.com/freedomofpress/securedrop/pull/1671) in 2017 for technical reasons
* [Possible race condition when two Journalists Reply to same Source simultaneously](https://github.com/freedomofpress/securedrop/issues/1728) (2017)

## Usability improvements implemented after 2016

* [Add globe icon in the locale dropdown for better understanding](https://github.com/freedomofpress/securedrop/pull/3121) (2018)
* [Css: Delete confirmation with css-only modal](https://github.com/freedomofpress/securedrop/pull/2946) (2017)
* [Localization](https://github.com/freedomofpress/securedrop/issues/480) (2017)
* [Added expiration to sessions](https://github.com/freedomofpress/securedrop/pull/1494) (2017)
* [indication of which journalist is logged in](https://github.com/freedomofpress/securedrop/issues/2293) (2017)
* [Improve the login form usability by making input fields larger](https://github.com/freedomofpress/securedrop/pull/2417) (2017)

## Proposed usability improvements

* [Add injectable organization name to source/journalist interface](https://github.com/freedomofpress/securedrop/issues/1575)
* [Change reset buttons for YubiKey/Authenticator in Journalist/Admin interface](https://github.com/freedomofpress/securedrop/issues/1572)
* [Show message for journalists when replies are deleted](https://github.com/freedomofpress/securedrop/issues/3097)
* [Downloaded submissions should reflect the logged in journalist's status](https://github.com/freedomofpress/securedrop/issues/3074)

## Journalist workflow improvements unrelated to the web interface

* [daily email alert to journalists about submissions received in the past 24h](https://github.com/freedomofpress/securedrop/pull/2803) (**in progress**)
* [Add simple GUI updater for Tails journalist workstation ](https://github.com/freedomofpress/securedrop/issues/3076) (**in progress**)
* [better documentation for a journalist working with the SVS](https://github.com/freedomofpress/securedrop/issues/2721)

# Problems with our current approach to the journalist interface

In the past, user interaction were designed and implemented based on private conversations and developer's intuition. This is problematic because:

* We have no trace of the conversations that led to a design decision. When the time comes to challenge the assumptions (for instance, is the shared inbox a good idea?), we risk introducing a regression. For instance, we could decide to revert the [force journalists to use diceware passwords](https://github.com/freedomofpress/securedrop/pull/1509) because journalists complain about these long passwords and we have no record of the user research that led to this decision.

* We do not conduct user research before implementing a change in the journalist workflow. For instance the idea [periodically send email notifications to journalists](https://github.com/freedomofpress/securedrop/issues/544) lingered during a few years and that gave it some legitimity. The decision to implement it was motivated by a private conversation between a journalist new to SecureDrop and a developer, late 2017. It was a [significant effort that lasted months](https://github.com/freedomofpress/securedrop/pull/2803) and involved five developers. Because there was no user research, there is a chance that journalist do not actually want that change, which would be a waste of developer time.

# Proposed methology

* Intercept interviews with journalists who are SecureDrop users either [generic](https://lab.securedrop.club/main/ux/wikis/SecureDrop-User-Interview-Script) or more specific (for instance focused on the journalist interface rather than the broader SecureDrop usage).
* Compile an [affinity diagram](https://www.nngroup.com/articles/affinity-diagram/) based on the interview transcripts
* Create a [forum thread](https://forum.securedrop.club/c/ux) to figure out how to approach a desired workflow modification
* Conduct paper based or prototype experiments with users to validate the change
* Create one or more [issues](https://github.com/freedomofpress/securedrop/issues/new) to discuss the implementation of a desired workflow change
* Implement the issues
