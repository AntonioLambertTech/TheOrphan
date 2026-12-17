Watch the video: [TheOrphan video](https://github.com/AntonioLambertTech/TheOrphan/releases/tag/v1.0)

# TheOrphan

FaceTime Lockdown Mode bypass Apple reproduced, said no security vulnerability, then patched in iOS 27.3.

Apple reproduced it December 9, 2026, said it is not a security vulnerability December 14, then patched it in iOS 27.3 and took credit for the CVEs.

Hidden live mic and camera, no FaceTime interface, no way to mute or end, silent added people, handoff persistence, locked phone, Lockdown Mode bypass, zero-click reentry until restart, Live Captions transcript and translation.

Logic bug that turns into persistent spyware-like access until restart.

Full write-up: [TheWriteUp](https://github.com/AntonioLambertTech/TheOrphan/blob/main/TheWriteUp)

BugDisclosures: https://bugdisclosures.com/case/kqaCXoTijiKMjbNoflUc

## Lockdown Mode design

Lockdown Mode was tied to call state, not actual media flow. Once that state was corrupted and the session was no longer tied to a call, Lockdown stopped protecting the features listed under its protection while mic and camera stayed live. This Lockdown Mode design is similar to a backdoor.
