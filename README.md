# Sky Climb

A 3D platform-climbing game. Open `index.html` or visit the Vercel deployment.

Climb the same tower every run: green platforms are steady, orange ones move,
small pink ones are tricky. Every 100 m there's a two-story mansion — press
**D** (or tap **DOOR**) at the door to open it and find the gold trophy inside.
You have 3 lives (hearts): a bad fall costs one and respawns you on the
highest platform you reached; lose all 3 and the climb is over.
Your player name is saved on your device, and you need one to play.
The instructions card scrolls on small screens.

## Multiplayer (browser, host approval)

Peer-to-peer in the browser (WebRTC via the PeerJS public broker for
signaling; no backend or database):

1. Host: enter your player name, tap **Host a room**, share the 6-letter code.
2. Friend: enter their player name and the code, tap **Ask to join**.
3. Host taps **Approve** or **Deny**. Only approved players join and see
   each other's climbers on the same tower. Everyone looks the same
   (orange jacket, teal cap) with the same walking animation. Positions
   sync 60 times a second on a low-latency channel with prediction, so
   other climbers move smoothly. Moving (orange) platforms run on a
   shared clock synced to the host, so they are in the same place for
   every player at the same moment.

Online accounts and the leaderboard live in the Muse version of Sky Climb.

Managed via GitHub; Vercel deploys from this repository.
