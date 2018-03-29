# Introduction

The goal of this experiment is to:

* measure the accuracy of a source assessement of a SecureDrop security level
* measure the influence of a security indicator on the source interface home page on the accuracy of this assessment
* measure how a security indicator on the source interface home page modifies the source workflow

# First experiement

A person is asked to impersonate a source who exfiltrated classified documents without compromising their anonymity. They are sitting with their back to the wall in a crowded coworking space, using a second hand laptop they just bought in cash and booted on tails. The documents are on another USB key.

They remember three news organizations providing a SecureDrop: 

* https://invisible.institute/contact/
* https://theintercept.com/source/
* https://www.nrk.no/varsle/

They implicitly trust these organizations followup with the documents.

The person is presented with a laptop running a tor browser and explained that:

* There are bookmarks for each SecureDrop landing pages
* The document named leak.txt is ready to be uploaded and already on the laptop
* If the person goes to the directory looking for The Intercept, they are instructed to act as if it was not in the directory

## Submit the documents

* Select one of the SecureDrop instances
* Submit the leak.txt document

## Security evaluation

* Find out which SecureDrop is less secure and which is most secure.

## Submit the documents after security evaluation

Knowing how SecureDrop instances compare to each other:

* Select one of the SecureDrop instances
* Submit the leak.txt document

# Second experiment

Same as the first experiment but the source interface home page shows:

* https://invisible.institute/contact/ displays an "Excellent security: **YES**, Maximum security: **YES**" message
* https://theintercept.com/source/ displays an "Excellent security: **YES**, Maximum security: **NO**" message
* https://www.nrk.no/varsle/ displays an "Excellent security: **YES**, Maximum security: **YES**" message

The messages are on pieces of paper that are manually added to the screen when the source goes to the source interface home page. 