# Introduction

The journalist interface covers how a journalist interacts with the online server in which encrypted submissions from sources are stored.

# Description

* The journalist accesses a web interface which is only accessible as a .onion service
* The web interface implements a webmail like interface, [introduced in 2011](https://github.com/freedomofpress/securedrop/commits/8b1b3580137a57c76f27a9c90101926255da2b5b)
* All documents and messages are encrypted and cannot be read from the web interface, the journalists must download them, copy them to the airgap workstation that has the private key to decrypt them

# Issues

Over the years, a number of improvements were implemented to improve the journalist interface and some of them were suggested but not acted upon, or left in a draft state implementation that could be resumed:

* [1550 - proposing retirement of Shared Inbox](https://github.com/freedomofpress/securedrop/issues/1550) (2017)
* [1488 - create *per user* vs. per newsroom individual message starring](https://github.com/freedomofpress/securedrop/issues/1488) (2016)
* [98 - Allow sources contact specific journalists](https://github.com/freedomofpress/securedrop/issues/98) (2013)
* [1356 - Allow sources to choose specific destinations for their submissions](https://github.com/freedomofpress/securedrop/issues/1356) (2016)
* [1170 - Submission categories] (https://github.com/freedomofpress/securedrop/issues/1170) (2015)
* [1489 - Conversation history in the Secure Viewing Station](https://github.com/freedomofpress/securedrop/issues/1489) (2016)
* [1540 - Recommended 0.4 JOURNALIST UI fixes](https://github.com/freedomofpress/securedrop/issues/1540) (2017)
* [1355 - Assign journalists to specific sources](https://github.com/freedomofpress/securedrop/issues/1355) was [implemented](https://github.com/freedomofpress/securedrop/pull/1359) in 2016 and [withdrawn](https://github.com/freedomofpress/securedrop/pull/1671) in 2017 for technical reasons