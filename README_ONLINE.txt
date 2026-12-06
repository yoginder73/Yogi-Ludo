GLASS LUDO - ONLINE MULTIPLAYER  (Developed by Yoginder Singh Negi)
===================================================================
HOW PLAYERS JOIN
 1. Host opens the game > "Play Online with Friends" > type name > "Create room".
 2. A 4-letter ROOM CODE appears. Tap "Invite friends" (share on WhatsApp etc.) or "Copy link".
 3. Friends open the link (or open the game, tap Play Online, type name + code, Join).
 4. When 2-4 players are in the lobby, the host taps "Start game".
 5. Each player taps the dice / their goti only on their own turn. Dice are rolled by the server (fair).
 If someone refreshes or loses signal, they just reopen the link and rejoin their seat automatically.
 If a player leaves for good, the host gets a "Skip" button on that player's turn.

THE GAME MUST RUN ON A COMPUTER/SERVER THAT EVERYONE CAN REACH. Choose one:

A) SAME WI-FI (family at home) - easiest
   python ludo.py
   Friends open the "Same Wi-Fi friends" address printed in the window (http://192.168.x.x:8000).

B) FRIENDS ANYWHERE, from your own PC (free, temporary link)
   1. Run:  python ludo.py
   2. In a second window run ONE of:
        cloudflared tunnel --url http://localhost:8000      (Cloudflare, no signup)
        ngrok http 8000                                       (ngrok, free account)
   3. It prints an https:// link. Open it yourself, create the room and share the invite.
   (Your PC must stay on while playing.)

C) ALWAYS-ON FREE HOSTING  (one service; for static site + web service see DEPLOY_STATIC_AND_API.md) (e.g. Render.com) - no PC needed
   1. Put these files in a GitHub repository (ludo.py, requirements.txt, render.yaml).
   2. On render.com: New > Web Service > connect the repo.
      Runtime: Python.  Start command: python ludo.py   (Free instance)
   2b. IMPORTANT FOR SPEED: choose the Region nearest to your players (for India choose Singapore).
       A far region (e.g. USA) makes every move arrive late. The region cannot be changed later.
   3. After deploy you get https://your-name.onrender.com - that is your permanent game link.
   Notes: free instances sleep when idle (first open can take ~1 minute). Rooms are kept in memory, so they
   disappear if the server restarts. Any host that can run "python ludo.py" and gives a PORT works
   (Railway, Fly.io, Koyeb, a VPS...).

INSTALL AS AN APP: open the hosted https link in Chrome on Android > menu > "Add to Home screen".

GAME OPTIONS: choose how many goti must reach home to win (1-4); press 🏁 Finish to end a game early (online: host only).

RESUME / CLOSE SESSION
 If the app or browser closes by accident, just open the game again: a "Welcome back" screen offers
 "Resume" (offline game or online room) or "Close session" to discard it. Online, your seat is kept, so you
 rejoin as the same player and the game replays instantly. Closing the session before the game starts frees
 your seat (if the host closes, the room closes).
 Rooms are saved to ludo_rooms.json next to ludo.py, so on a PC/VPS they even survive a server restart
 (free cloud hosts with a temporary disk lose them on restart).

LOWEST LATENCY (REAL TIME)
 - Game now uses WebSockets (one always-open connection) and your own taps react instantly (dice spins, token moves)
   without waiting for the server.
 - The biggest factor is DISTANCE to the server. Best: a small server in your country.
   Example for India: a VPS in Mumbai/Bangalore (AWS Lightsail Mumbai, DigitalOcean Bangalore, Oracle Cloud Mumbai free tier).
     1. Install Python 3, copy ludo.py to the server, run:  PORT=8000 python3 ludo.py
        (keep it running with:  nohup python3 ludo.py &   or a systemd service)
     2. Open port 8000 in the provider's firewall, share  http://SERVER-IP:8000
        For https (needed for Add-to-Home-screen / install): run on the server
        cloudflared tunnel --url http://localhost:8000   and share the https link it prints.
 - Next best: Render with Region = Singapore. Avoid far regions (USA/Europe).
 - Watch the 🟢 ms badge at the top of the screen: under 150 ms feels real time.

QUIT: the 🚪 Quit button (top-left, during a game) lets any player leave. Offline it returns to the menu.
 Online, the others carry on: the quitter's turns are skipped, the host role passes to someone still playing,
 and if only one player remains that player wins.

MAKE THE WEB VERSION AVAILABLE TO MULTIPLAYER (anyone, any phone/PC browser - nothing to install):
 1. Put ludo.py on a server people can reach (Render.com free / a VPS / your PC + tunnel) - see options A, B, C above.
 2. Open the server's https link, tap "Play Online with Friends", create a room, press "Invite friends".
 3. Friends open the shared link in any browser, enter a name, and join. The host presses Start.

FUN EFFECTS: when a goti is cut, the killer turns into a cartoon hammer that smashes the victim while a cartoon dhol player
 plays a Punjabi dhol and shouts "Wo maara!". When a goti reaches home, a wedding shehnai plays and a cute girl pushes
 the lota (griha pravesh). Voices use the phone's text-to-speech (Hindi voice is used if installed).


SLOW / LATE MOVES: the ping badge (bottom-right) is the round trip to your server. Under 150 ms feels instant.
 A high number (e.g. 400 ms) is distance or a weak connection, not the game. Fix it by: (1) hosting in or near your country
 (India: a VPS in Mumbai/Bangalore, Oracle Cloud free tier Mumbai, Fly.io 'bom', AWS/Google Mumbai), (2) Render region Singapore at least,
 (3) Wi-Fi or strong 4G/5G, no VPN/data saver, (4) an always-on server (free Render sleeps when idle).


HOME-LANE RULE: a token enters its home lane once its player has cut at least one opponent token. If nobody has been cut yet, the token
 skips the lane the first time it passes and goes round the board once more; on the next round it can enter. (No automatic walking home.)
THREE SIXES in a row: turn lost, tokens go back, and a big thumbs-down 👎 falls on the player's start square.

GAME FROZE, or ONE PLAYER CANNOT ROLL THE DICE?  (no more "sync")
 The SERVER now holds the game rules and the real position of every goti. It checks every roll and move, so a phone can
 never put the game into a wrong position; phones only draw what the server says (and keep a copy to animate).
 - A phone that reconnects, reloads, wakes from sleep or joins late is simply shown the real position at once.
 - Every phone compares its picture with the server's whenever it is idle. If they ever differ, it asks for the real
   position and redraws it (about a second) - no replay, nobody else is disturbed.
 - A tap that arrives at the wrong moment (not your turn, too late) is refused and that phone is shown the real position.
 - After a server restart the saved game is rebuilt from its log in an instant.
 - 🔄 Sync (top-left) asks for the real position right now. Press it AGAIN within a minute to reload this phone only.

15-SECOND TURN TIMER + COMPUTER PLAYER (online)
 A countdown "⏱ 15s" shows under the dice for the player whose turn it is.
 - Dice not rolled in 15 s: the server ROLLS for the player and MOVES a goti by itself (it does not wait for the player).
   It picks like a sensible player: reach home > cut an opponent > come out of the yard > safe square / home lane >
   run from danger > advance. A goti not chosen within 15 s after the player's own roll is moved the same way.
 - 3 timeouts IN A ROW (any roll by the player himself starts the count again): the computer takes charge of that seat
   and plays it until the game ends. Everybody sees "🤖 Computer plays for <name> now", the seat shows a 🤖, and
   that player's taps are ignored. Works even if the phone is switched off, so the game never waits for a missing player.
 - Never while a problem is being corrected: the timer waits during any reconnect / redraw and starts again from 15.
 - The server keeps this through a restart (it is rebuilt from the saved game).
 Test quickly: start the server with  LUDO_TURN_SECS=3  to use a 3-second timer instead of 15.

WIDER PATH (Classic theme, phone held upright)
 The board is taller than wide (cells 1 : 1.24), so the path is wider and easier to read. Gotis keep their size and stay
 round; the dice is not part of the board and stays square. On a sideways screen the board stays square.

CLASSIC YARD
 In the Classic theme the circles in each yard are round and every goti in the yard stands exactly on the centre of its circle.

GRIHA PRAVESH (when a goti enters its home)
 Golden rays and a turning rangoli flower appear around that goti (the goti stays visible on top), with a
 "GRIHA PRAVESH - <name> reached home!" banner and a temple bell. About 3 seconds; shorter in Lite mode.
