# Palegill

A browser arcade game: glowing salamanders surf leaves through a dark cave and shoot each other with bows. Solo, or up to six players over WebRTC.

Everything is in `index.html`. There is no build step. Serve the folder with any static server, or push it and turn on GitHub Pages.

## Multiplayer

One player hosts and shares a five-letter code or invite link. Browsers connect directly to the host with WebRTC. [PeerJS](https://peerjs.com)'s free public broker introduces them to each other, and carries no game traffic.

- Each player simulates their own salamander. The host simulates rivals and weather.
- The sea is computed from a shared clock, so it is the same for everyone.
- If the host leaves, the game ends.
- Some pairs of networks cannot connect directly. The host can then add a TURN relay under Settings, Party, Relay. Guests need nothing. The login is kept in the host's browser, never in this repo.
