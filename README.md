# Palegill

A browser arcade game: glowing salamanders surf leaves through a dark cave and shoot each other with bows. Solo, or up to six players over WebRTC.

Everything is in `index.html`. There is no build step. Serve the folder with any static server, or push it and turn on GitHub Pages.

## Maps

- **The Cave** (`#cave`): one sea under a stone roof. Solo or party.
- **The Drift** (`#void`): globs of water floating in a void, each with its own gravity and waves. Dive through them, ride a tendril between them, shoot down wingkin. Solo only.

## Multiplayer

One player hosts and shares a five-letter code or invite link. Browsers connect directly to the host with WebRTC. [PeerJS](https://peerjs.com)'s free public broker introduces them to each other, and carries no game traffic.

- Each player simulates their own salamander. The host simulates rivals and weather.
- The sea is computed from a shared clock, so it is the same for everyone.
- If the host leaves, the game ends.
- Some pairs of networks cannot connect directly. The host can then add a TURN relay under Settings, Party, Relay. The login is kept in the host's browser, never in this repo. Invite links copied while a relay is on carry the login for the guest too, so share them only with people you play with.
- On the same Wi-Fi, a join can fail because browsers hide local addresses behind names that some routers drop. Settings, Party, "Same Wi-Fi, but it will not connect" briefly asks for the microphone, which makes the browser show the real address. No audio is recorded or sent.
- When a join fails, the guest's device sends a short connection log to the host through the matchmaker. Settings, Party, Copy report shows both sides.
