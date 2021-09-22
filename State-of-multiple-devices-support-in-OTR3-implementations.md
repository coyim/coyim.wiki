(NOTE: THIS PAGE IS NOW DEPRECATED, SINCE THE CONTENT IS NO LONGER RELEVANT)

### Background

Multiple devices is supported in OTR3 by the use of instance tags. A OTR3 conversation is established between two (and only two) devices identified by their instance tags. Every other device that supports OTR3 and is not taking part in this OTR3 conversation MUST ignore messages not addressed to them.

This should just work (tm) in OTR3 clients, and naturally will absolutely not work in OTR2 clients or non-OTR clients.

From a user's perspective, there's a conversation between Alice and Bob, but from a protocol perspective it is a conversation between Alice's instance 902 (her phone) and Bob's instance 356 (his computer).

### Message Synchronization

What happens if Bob decides to continue the conversation on his phone? A new OTR3 conversation must be established between Alice's phone and Bob's phone, and messages must be exchanged in this new OTR3 conversation.

Message synchronization has the goal of making this experience seamless at the protocol level (at some cost): encrypted messages are synchronized so that every device has the full transcript of the conversation.

Message synchronization is, by design, out of scope of OTR3, although client implementations may decide on how manage OTR3 conversations with multiple devices from the same "contact", and group them on the same "window" to streamline the chat history for the sender.

OMEMO's main advertised benefit is support to message synchronization and they seem to consider it an essential part of multiple devices support, since their [feature comparison table](https://conversations.im/omemo/) claims that OTR (3?) does not support "Multiple Devices" as a feature. 

### Multiple devices support in multiple OTR implementations

TODO: Put together a table comparing how different clients support multiple devices in their UI.
Note: Every client that does not support OTR3 will probably fail at this, because they can't determine when multiple devices are talking through the same "transport" (an XMPP conversation between two JIDs).

See https://github.com/otrv4/otrv4/wiki/Client-OTR-implementation-overview for an overview of OTR version support across different clients.

### Our approach to multiple devices

TODO: Explain how we are planning to address this issue using XMPP (locking/unlocking a conversation to a full JID vs bare JID) and instance tags.
