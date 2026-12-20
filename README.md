# Sky Climb 🎮

A 3D platform-climbing game. Open `index.html` or visit the Vercel deployment.

Climb the same tower every run: green platforms are steady, orange ones move,
small pink ones are tricky. There are **100 mansions** — one every 100 m, all
the way up to **10,000 m**, each with its own sign. Near a mansion door,
on-screen words tell you to press **D** (or tap **OPEN DOOR**) to open it, and the
gold trophy is right inside the door, easy to grab. The platforms around
each mansion are closer, lower, and bigger, so arriving and leaving are
easy, and the hardest jumps higher up are a tiny bit smaller than before.
Your sword swings straight forward in a chop, blade pointing the way you face.
You have 3 lives (hearts): a bad fall costs one and respawns you on the
highest platform you reached; lose all 3 and the climb is over.
Everyone carries a **sword**: click your mouse (or tap **SWING SWORD**) for a quick
straight-forward Minecraft-style chop and knock other players back and up
into the air.
Your player name and best height are saved on your device, and you need a
player name to play. The game opens on a main menu: **PLAY**, **HOW TO PLAY**
(scrollable instructions), and **MULTIPLAYER**, with a way back to the main
menu from the game-over screen.

## Multiplayer (browser, host approval)

Peer-to-peer in the browser (WebRTC via the PeerJS public broker for
signaling; no backend or database):

1. Host: enter your player name on the main menu, tap **MULTIPLAYER**, then
   **Host a room**, and share the 6-letter code.
2. Friend: enter their player name, tap **MULTIPLAYER**, type the code, and
   tap **Ask to join**.
3. Host taps **Approve** or **Deny**. Only approved players join and see
   each other's climbers on the same tower. Everyone looks the same
   (orange jacket, teal cap, same sword) with the same walking animation.
   Positions sync 60 times a second on a low-latency channel with
   prediction, so other climbers move smoothly. Moving (orange) platforms
   run on a shared clock synced to the host, so they are in the same place
   for every player at the same moment. Sword hits are checked by the host
   (range, facing, cooldown), so only approved players can knock each
   other flying.

This website is the only version of Sky Climb; there are no online accounts.

`welcome.html` is the MisterSeb welcome page listing Seb's games.
`vercel.json` rewrites the root path to it only for the `misterseb.com`
and `www.misterseb.com` hosts, so `skyclimb.misterseb.com` still opens
Sky Climb directly.

Managed via GitHub; Vercel deploys from this repository.
