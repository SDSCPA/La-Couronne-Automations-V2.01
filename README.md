# La Couronne Automations

Discord.js v14 bot for the La Couronne community. Includes application panels and review buttons, regulations menu, Support/HR tickets with private channels and transcripts, rank promotion/demotion, infractions, moderation, announcements, activity tracking, command logs, and interactive deployments with attendance tracking.

## Requirements
- Node.js 24.17 or newer
- A Discord application/bot and the server's IDs
- Bot intents: Server Members Intent and Message Content Intent

## Setup
1. Create a bot in the Discord Developer Portal and invite it with `bot` and `applications.commands` scopes.
2. Give it only the permissions it needs: View Channels, Send Messages, Embed Links, Read Message History, Manage Channels, Manage Roles, Moderate Members, Kick Members, and Ban Members. Put its role above the roles it must manage.
3. Copy `.env.example` to `.env` and fill in `DISCORD_TOKEN`, `CLIENT_ID`, and `GUILD_ID`. Never share or upload `.env`.
4. Run `npm install`, then `npm start`. Slash commands register automatically on startup.
5. Use `/application`, `/regulations`, and `/ticket-panel` in the channels where you want the panels. Management can use `/start-deployment` to publish a deployment with an optional co-host, type, description, notification role, and banner image. Members can register with Attend, view the attendee list, and the host/co-host or Management can end it. `/end-deployment` also ends the active deployment.

## Staff access
- Management role can use administrative commands, accept/deny applications, claim tickets, and access both ticket types.
- Support role can accept/deny applications and claim tickets. Support cannot use administrative commands.
- Support tickets notify Support; HR tickets notify Management. Both staff roles can access ticket channels. Ticket closings are available to everyone who can view the ticket.

## Persistent hosting
For Railway or another host, set the environment variables in the host dashboard. Attach a persistent volume and set `DATA_DIR=/data` so activity, applications, ticket numbers, and records survive restarts. Do not commit `.env` or bot tokens to GitHub.

## Important role configuration
The role and channel IDs supplied for La Couronne are configured in `index.js`. If you change Discord roles/channels, update the matching IDs there. The bot must have Manage Roles and its highest role must be above the Member, rank, Support, and Management roles.


## Shift logging and weekly waves
- `/shift manage`, `/shift active`, and `/shift leaderboard` are available only to members with the Member role.
- Shift records are posted to channel `1577454339314688190`; break time is excluded from worked time.
- `/wave log` is Management-only. It becomes available after the Friday 6:00 PM America/Los_Angeles boundary, previews the report privately, and requires a Management member to confirm before the report is posted and the next wave begins. No automatic wave close or logging runs.
