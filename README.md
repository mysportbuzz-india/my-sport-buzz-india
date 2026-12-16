# MY SPORTS BUZZ — Full-stack Cricket Tournament Manager

A GitHub-ready Node.js application with a responsive web UI, server-side data persistence, Admin/Scorer roles, live score updates over Socket.IO, tournament settings, teams and squads, match creation, ball-by-ball scoring, points table/NRR, YouTube Live embed, public live-score page, and JSON backup/restore.

## Features
- Admin and Scorer login (server-side credentials; passwords are not stored in browser code).
- Admin controls tournament name, maximum teams, default overs, format and YouTube stream URL.
- Team, captain and player/squad management.
- League, Knockout and Friendly match creation; per-match overs/date/venue.
- Toss, innings, runs, wickets, wides, no-balls, undo and match result.
- Live score refresh to connected viewers via Socket.IO.
- Points table and a basic NRR calculation from recorded innings.
- Top-four semi-final creation from the current points table.
- Public Live Score + YouTube stream page (no login needed).
- Admin JSON export/import and reset.
- JSON data file stored on the server. For hosted use, attach a persistent disk.

## Run locally
1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env`.
3. Set strong unique values for `JWT_SECRET`, `ADMIN_PASSWORD` and `SCORER_PASSWORD`.
4. Run:
   ```bash
   npm install
   npm start
   ```
5. Open `http://localhost:3000`.

Default usernames are `admin` and `scorer`; passwords come from `.env`. Never deploy with example passwords or the development JWT secret.

## Deploy from GitHub (recommended: Render)
GitHub Pages only serves static files and cannot run this Node.js backend, login API, Socket.IO or persistent server storage. Deploy this full-stack repository to a Node hosting service such as Render:
1. Create a GitHub repository named `my-sports-buzz`.
2. Upload the contents of this folder (not the outer folder) and commit.
3. In Render, choose **New + → Blueprint**, connect the GitHub repository and apply `render.yaml`.
4. Set `ADMIN_PASSWORD` and `SCORER_PASSWORD` as secret environment variables when prompted. Use long, unique passwords.
5. Deploy. Render's persistent disk is mounted at `/var/data`, so tournament data survives service restarts on a paid/persistent-disk plan.
6. Open the deployed Render URL. The same URL serves Admin, Scorer and public live-score pages.

If deploying manually instead of using Blueprint, set `Build Command: npm install`, `Start Command: npm start`, add a persistent disk mounted at `/var/data`, and set `DATA_FILE=/var/data/data.json`, `JWT_SECRET`, `ADMIN_PASSWORD`, and `SCORER_PASSWORD`.

## Live stream notes
The app embeds a YouTube Live/video URL supplied by Admin. It does **not** originate a camera broadcast or replace YouTube Live/OBS. Start the broadcast on YouTube/your streaming platform, then paste its URL in Admin → Settings → YouTube Live URL. Ensure the YouTube stream allows embedding and is public/unlisted as intended.

## Important limitations
- This is a practical starter system, not a professional cricket scoring engine. Batter-by-batter attribution, bowler figures, extras breakdown, DLS, super overs, tie-break rules and official all-out NRR rules are not implemented.
- The current NRR uses overs actually recorded; confirm competition rules for all-out innings before publishing official standings.
- Credentials are configured through hosting environment variables. Change them through the hosting dashboard; do not put passwords in GitHub.
- Back up regularly using Admin → Settings → Export JSON Backup.
- For production use, enable HTTPS (provided by Render), use strong secrets, restrict hosting access and test backup/restore.
