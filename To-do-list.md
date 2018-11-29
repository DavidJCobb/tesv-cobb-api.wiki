**Last updated:** Nov 29 2018

***

Ensure the collision-primitive patch is up-to-date with the working code in CobbPos.

***

A question from older code: Why does the TeleportMarkerService clear itself in the load method (i.e. when switching from a session with markers to a session without), and not in response to SKSE's PreLoad event? Just an oversight?

***

Message::WillCrashDueToLength needs to be tested on a Message that will crash.