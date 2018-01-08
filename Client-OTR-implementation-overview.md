This page tries to give a rough overview of the OTR implementation and version for different clients.
It's meant to help debugging of OTR problems. Hopefully it shows soon OTRv4 implementations as well.
See also the [otr.im client list](https://otr.im/clients.html) or the [wikipedia otr client list](https://en.wikipedia.org/wiki/Off-the-Record_Messaging#Client_support) for available clients.

# Multi-platform

## [Gajim ](https://gajim.org/)

- [gotr plugin](https://dev.gajim.org/gajim/gajim-plugins/wikis/OffTheRecordPlugin) is based on the [pure python otr (potr) lib](https://github.com/python-otr/pure-python-otr), which only supports OTRv2 in latest release (for more details see weechat-otr notes)

# Linux

## [irssi-otr](https://github.com/cryptodotis/irssi-otr)

- Based on [libotr](https://github.com/off-the-record/libotr), supports OTRv3 in latest release

## [weechat-otr](https://github.com/mmb/weechat-otr)

- Supports only OTRv2 in latest release
- Based on the [pure python otr (potr) lib](https://github.com/python-otr/pure-python-otr)
- [potr CHANGELOG](https://github.com/python-otr/pure-python-otr/blob/master/CHANGELOG#L11) talks about `work towards supporting OTRv3. no instance tag support yet`. [Issue for implementing OTRv3 instance tags shows no progress since 5 years](https://github.com/python-otr/pure-python-otr/issues/28).

## [bitlbee-otr](https://wiki.bitlbee.org/bitlbee-otr)

- Based on [libotr](https://github.com/off-the-record/libotr), supports OTRv3 in latest release

# [Profanity](http://www.profanity.im/)

- Based on [libotr](https://github.com/off-the-record/libotr), supports OTRv3 in latest release (see http://www.profanity.im/otr.html)

# Android

## [Chatsecure](https://github.com/guardianproject/chatsecureandroid)

- Based on [otr4j](https://github.com/otr4j/otr4j) which supports up to OTRv3

## [Zom for Android](https://github.com/zom/zom-android)

- [UX-focused Fork of Chatsecure](https://chatsecure.org/blog/chatsecure-conversations-zom/)
- Based on [otr4j](https://github.com/otr4j/otr4j) which supports up to OTRv3

## [Conversations](https://github.com/siacs/Conversations)

- Based on [otr4j](https://github.com/otr4j/otr4j) (?) which supports up to OTRv3