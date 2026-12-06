# Code Nexus — Twitch Setup

**Draft for v1.0.0 tester release. Exact authorization flow and control labels require validation against the final installer. Do not distribute as final instructions.**

Complete the [Quick Start](QUICK_START.md) first. Use your own Twitch broadcaster and intended bot account. Have OBS Studio or Streamlabs Desktop available.

## Connect Twitch
1. Locate Twitch under Connections.
2. Follow the supported authorization procedure presented by the application. Developer application requirements and permissions will be documented after clean-account verification.
3. Verify the intended account before granting access; never authorize the wrong signed-in account.
4. Select the broadcaster channel, start the listener and check its connection status. A saved authorization is not proof of a connected listener.
5. Send a harmless test message and check that Nexus receives it.

## Test replies
Select Stream Mode and a conservative address-only reply setting if available. Confirm the bot account, response enablement, cooldowns and output routing. Send an addressed test message; check for one intended response and no duplicates. Enable public replies only when you want the bot to post.

## Capture voice
Test PC playback locally first. In OBS or Streamlabs, use an appropriate audio source supported by your installed version and select the actual Nexus application or playback route. Verify the audio meter and a local recording. Avoid capturing the same audio twice. Test microphone and game audio separately.

## Controlled stream test
Verify incoming and outgoing chat, bot identity, audible voice, reply rules and responsiveness. Only enable Game Awareness after confirming the selected window and privacy behavior. Disable public replies and stop the listener when finished.

If a test fails, report the version, expected and actual behavior, reproduction steps and redacted evidence. Do not share device codes, client secrets, access tokens, passwords or private chat.
