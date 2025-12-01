# Technical Debt

openDAW is in development since 2024. While we tried to remove technical debt in time, there are a few features that need a rewrite or enhancements.

## LiveStreamBroadcaster & LiveStreamReceiver
While working perfectly together in minimising engine to user-interface update delays to an absolute minimum, there is still room for improvements.

* LiveStreamBroadcaster's broadcast methods should either receive an idle-flag, if anybody on the receiving side is actually listening or not be called at all.
* LiveStreamBroadcaster should carve the typed-arrays and fields out of the SharedArrayBuffer to be written into. Right now, most broadcasters hold another typed-array to copy from.