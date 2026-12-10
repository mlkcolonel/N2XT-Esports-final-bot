# Simple Discord Bot

Commands: /dm, /dmall, /embed, /say, /join (24/7 VC), /leave, /setlogs, /staff-duty-panel, /ticket-panel
Logs: command usage, deleted/edited messages, joins/leaves, voice activity, tickets, staff duty.

## Discord Developer Portal
1. Create application -> Bot -> copy the TOKEN. Application ID = CLIENT_ID.
2. Bot tab -> enable **Server Members Intent** and **Message Content Intent**.
3. Invite with scopes `bot applications.commands` and permissions: Send Messages, Embed Links,
   Attach Files, View Channels, Connect, Speak, Read Message History, Manage Roles, Manage Channels.

## Tickets
Run `/ticket-panel` as a server manager and select the panel channel, the existing open and closed
ticket categories, and the staff role. The panel includes the supplied N2XT banner (`public/ticket-banner.jpg`)
and a menu for Order Products, Partnership, and Support Technique. New tickets are private to the
requester and staff. The requester or staff can close a ticket; closing moves it to the closed
category and hides it from the requester. Staff can reopen it from there.
The bot needs Manage Channels, and Send Messages, Embed Links, and Attach Files in the panel channel.

## Staff Duty panel
Run `/staff-duty-panel` with a text channel, at least one staff role (up to 10), and optionally:
- `banner`: a custom banner image (replaces `public/ticket-banner.jpg`)
- `receipt_channel`: a channel where accepted Off Duty receipts are posted (defaults to the panel channel)
- `footer`: custom footer text (defaults to `</> Coded By <Server Name> </>`)

The bot must have Manage Roles and its highest role must be above each selected staff role.
The panel's **Off Duty** button opens the Off Duty Request form (Raison + Duration in days, 1–365),
saves the member's selected roles, removes them, posts an **Off Duty Request Accepted** embed, and
restores the roles automatically after the duration. **Reset Roles** opens the Reset Member Roles
form so members with Manage Roles can restore a member's saved roles early by Discord member ID.
Pending restorations survive bot restarts. The reason is sent to the configured log channel (`/setlogs`).

## Deploy on Render
1. Push this folder (along with your `public/` folder containing the dashboard frontend and `ticket-banner.jpg`) to a GitHub repo.
2. Render -> New -> **Web Service** -> pick the repo.
   - Build command: `npm install`
   - Start command: `npm start`
3. Environment variables: TOKEN, CLIENT_ID, MONGODB_URI, CLIENT_SECRET, DASHBOARD_URL, SESSION_SECRET, (optional) MONGODB_DB, GUILD_ID.
4. Free web services sleep after ~15 min without traffic: add a free UptimeRobot HTTP(s)
   monitor pinging `https://your-app.onrender.com/health` every 5 min. A response with
   `"discordReady": true` confirms the bot is connected; a sleeping instance may need time
   to wake before it becomes ready. For guaranteed always-on service, use a paid instance.

## Dashboard
Open your Render URL. Login uses Discord OAuth: Developer Portal -> OAuth2 -> Redirects -> add
`https://your-app.onrender.com/callback` (exactly DASHBOARD_URL + /callback). Copy the Client Secret into CLIENT_SECRET.
Users see only servers where the bot is present AND they have Manage Server or Administrator.
DM All in the dashboard requires Administrator.

## MongoDB (Atlas)
1. Create a free cluster -> Database Access: add a user + password.
2. Network Access: allow `0.0.0.0/0` (Render has no fixed IP).
3. Connect -> Drivers -> copy the connection string into MONGODB_URI (replace `<password>`).
Settings (log channel, 24/7 voice channel, tickets, staff duty) are stored per server in the
`guild_settings` collection, so they survive Render restarts and redeploys.

## Local run
```bash
cp .env.example .env  # fill it in
npm install && npm start
```
