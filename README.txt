EGG RUSH - STICKMAN ARENA (PHP GAME)
====================================

FEATURES
- Register and log in with a username and password.
- Stickman arena with keyboard and phone touch controls.
- Grab the golden egg and take it to your blue nest.
- Score a delivery for 25 coins, 100 score, and 1 win.
- Punch cartoon rivals to keep them away.
- Buy mystery eggs for 60 coins and hatch pets.
- Pets generate coins automatically over time.
- Top 10 leaderboard ranked by score, wins, then coins.
- Pet income can accumulate for up to 8 hours while offline.

RUN IT IN KSWEB (ANDROID)
1. Extract the ZIP file.
2. Copy the whole "egg_stickman_game" folder into your KSWEB document root,
   usually the htdocs folder.
3. Start the PHP web server in KSWEB.
4. Open the local address shown by KSWEB, then add:
   /egg_stickman_game/
   Example: http://127.0.0.1:8080/egg_stickman_game/
5. Create an account. New accounts start with 100 coins.

IMPORTANT
- PHP must be enabled.
- The PHP process needs permission to write to the "data" folder.
- Player accounts and leaderboard data are stored in data/users.json.
- Keep the data folder private. The included .htaccess blocks direct access
  on Apache-based servers. For a public website, also configure the server so
  the data folder is outside the public web root.
- This is a local/single-server leaderboard, not a real-time online multiplayer
  game. Accounts on the same installed copy share the leaderboard.
- Back up data/users.json if you want to keep player accounts and progress.

PET EARNING RATES
- Sunny Chick (Common): 2 coins per minute
- Cloud Bunny (Uncommon): 3 coins per minute
- Flame Fox (Rare): 5 coins per minute
- Star Dragon (Epic): 10 coins per minute

SECURITY NOTES
- Passwords are stored using PHP password_hash().
- Requests use a per-session CSRF token.
- Change the default server configuration before publishing this game online.
