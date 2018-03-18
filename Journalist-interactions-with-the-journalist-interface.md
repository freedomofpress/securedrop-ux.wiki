# Introduction

The journalist interface covers how a journalist interacts with the online server in which encrypted submissions from sources are stored.

# Description

* The journalist accesses a web interface which is only accessible as a .onion service
* The web interface implements a webmail like interface, [introduced in 2011](https://github.com/freedomofpress/securedrop/commits/8b1b3580137a57c76f27a9c90101926255da2b5b)
* All documents and messages are encrypted and cannot be read from the web interface, the journalists must download them, copy them to the airgap workstation that has the private key that will allow them to decrypt them

# Issues

* [UX Wiki](https://lab.securedrop.club/main/ux/wikis/home)
* Forum conversations:
  * [UX category](https://forum.securedrop.club/c/ux)
  * [ SecureDrop simplification](https://forum.securedrop.club/t/securedrop-simplification-take-2/490)
* Github issues
  * [1550 - proposing retirement of Shared Inbox](https://github.com/freedomofpress/securedrop/issues/1550)
  * [1488 - create *per user* vs. per newsroom individual message starring](https://github.com/freedomofpress/securedrop/issues/1488)
  * [98 - Allow sources contact specific journalists](https://github.com/freedomofpress/securedrop/issues/98)
  * [1356 - Allow sources to choose specific destinations for their submissions](https://github.com/freedomofpress/securedrop/issues/1356)
  * [1170 - Submission categories] (https://github.com/freedomofpress/securedrop/issues/1170)
  * [1489 - Conversation history in the Secure Viewing Station](https://github.com/freedomofpress/securedrop/issues/1489)
  * [2803 - Daily "submission received in the past 24h" email alert to journalists](https://github.com/freedomofpress/securedrop/issues/2803)
  * [1540 - Recommended 0.4 JOURNALIST UI fixes] (https://github.com/freedomofpress/securedrop/issues/1540)
  * [1195 - Submission email notifications] (https://github.com/freedomofpress/securedrop/issues/1195)
  * [544 - Periodically send email notifications to journalists] (https://github.com/freedomofpress/securedrop/issues/544)

