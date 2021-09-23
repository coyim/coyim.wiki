This page is a living document. The goal is to describe the kinds of threats that CoyIM will protect against, which ones it will not. This initial version is fairly bare. We hope to expand it in the future.

## Assets

The assets are the things that CoyIM tries to protect. In this threat model, encryption keys and passwords are _not_ assets. They do not have any intrinsic value - instead, they are only as valuable as what they are actually protecting.

- The contact list
- Availability (when the user is online or offline, busy or occupied)
- Who a user talks to
- When a user talks to someone
- The content of a users communication
- The integrity of the content of a users communication
- Confirmation that a user said something
- What multi-user chat rooms a user takes part in
- The IP address of a user
- The account address (JID) of a user


## Adversaries

Adversaries are the entities that could potentially attack some of the assets. In some of these cases, the adversaries are bunched together. For example, a "server" adversary doesn't just mean the server, but anyone that have access to the server, such as the server hosting company, the system administrator, the XMPP administrator, anyone that manages to break in to the server, etc.

- A contact
- The users server
- The server of a contact
- The server of a chat room
- The ISP (or inbetween network provider) of a user
- The ISP (or inbetween network provider) of a contact
- The ISP (or inbetween network provider) of a server
- Someone with physical access to the computer of the user
- Someone with software access to the computer of the user
- Build servers
- Download servers
- The ISP (or inbetween network provider) of download servers
- The CoyIM developers


## Attacks


## Threats


## Mitigations
