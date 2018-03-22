# Description
The note is to support the discussion about the proposed feature](https://forum.securedrop.club/t/proposal-for-a-security-level-indicator-on-the-source-page/537)

------------------------

# The problem
Some SecureDrop did not follow the [recommended installation procedure](https://docs.securedrop.org/en/latest/overview.html) and do not provide the expected level of security. This is a problem when the source is mislead into thinking all SecureDrop instances offer the same level of security.

# The observations
The contributor knows of one SecureDrop instance which does not implement some important security recommendations such as the airgap machine or OTP.
Every new SecureDrop instance installed has the same source interface page and shows publicly when [looking for SecureDrop instances](http://www.onionsearh6bygec.onion/?q=securedrop).

## User's awareness that something's wrong

As a source, the process to verify a SecureDrop instance is legitimate and secure is:

* Go to the organization landing page
* Verify the SecureDrop onion URL listed in the landing page is in the [securedrop.org directory](https://securedrop.org/directory) which means the Freedom of the Press Foundation received a statement that the installation was done in conformance with the [recommended installation procedure](https://docs.securedrop.org/en/latest/overview.html)
* Verify at the bottom of the source page that the version displayed matchines the latest release advertised at https://securedrop.org

The source is not instructed to perform these verifications.

Example of organization not listed in the [securedrop.org directory](https://securedrop.org/directory): [Invisible Institute](https://invisible.institute/) [landing page](https://invisible.institute/contact/) and [SecurDrop instance](http://uhuak5r55e4lic7e.onion/) up-to-date with 0.6.

Example of an unbranded [SecureDrop instance](https://pubdrop4dw6rk3aq.onion/) running SecureDrop 0.4.3, with a vanity onion suggesting **pubdrop** is the organization that tried to set it up.


## Finding the issue
...

# Scale of the issue
...