#Welcome to the curly-octo-barnacle wiki!

Curly-Octo-Barnacle (COB) is a random repo name github generated when I went to push my TrinityCore project to github.


COB is a sideproject I (Rudi) started after playing on a 3.3.5a TrinityCore server. A friend wanted to see how easy/hard it would be to manage the server and database, as well as how it all worked. Naturally, after navigating the database became easy I wanted to introduce new features. Specifically a Slack handler. In theory, the .announce (or shortened .a) command should not only produce a cross-faction announcement in the chat but it should also send a message to Slack, specifically in a WoW channel. I have seen this form of integration with webservers before, but never Slack. Also, a message posted in Slack should be sent to the server, appearing ingame like a .a announcement, with the [username]: $message format. 



Currently I am looking into the SlackRtm library as it is C++ like TrinityCore.

Repositories in use:

    https://github.com/daniel1111/SlackRtm
    https://github.com/TrinityCore/TrinityCore


Contributors:

Myself (Rudi)

Ezra N. 

SlackRtm developer daniel1111

TrinityCore developers - A very special thank you to the TC developers as without them, none of this would be even remotely possible.