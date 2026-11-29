# BotGhost Reference

A single-file reference for **BotGhost**, the no-code Discord bot maker: what it can and can't do, variables, objects, events, actions, limits, plans and updates.

- **Compiled:** 2026-11-26 (revision 4, updated 2026-11-29)
- **Sources:** https://botghost.com/docs, https://botghost.com/whats-new, https://botghost.com/changelog, the docs pages linked from them (Variables, Actions, Command & Event Builder, Events, Conditions, Options, Data Storage, Collections, Objects, Timed Events, Webhooks, Premium Features, Create Your First Bot), and the individual release posts from 13 Sep to 30 Sep 2026 (Scheduled Event Blocks, Forms V2, Collab Roles and Permissions, Version History, Data Storage, DM Commands, Update Roundup, Builder Update, Bot Presence).
- **Caveat 1:** BotGhost's docs say plan and limit info "may be inaccurate or out of date". Treat limits as a snapshot.
- **Caveat 2:** Docs pages and release posts sometimes disagree because the docs lag behind. Example: the Collections docs page still says collections hold "text or numbers", while the 21 Sep release added **Collection of objects**. Where they conflict this file follows the newer release post and says so.
- **Caveat 3:** The per-block pages (every option of every action) were not all read; see [Known gaps](#17-known-gaps).

---

## Table of contents

1. [What BotGhost is](#1-what-botghost-is)
2. [Can and can't do](#2-can-and-cant-do)
3. [Setup](#3-setup)
4. [Builder concepts](#4-builder-concepts)
5. [Commands](#5-commands)
6. [Options](#6-options)
7. [Conditions](#7-conditions)
8. [Actions](#8-actions)
9. [Events](#9-events)
10. [Variables](#10-variables)
11. [Object variables (Discord objects)](#11-object-variables-discord-objects)
12. [Data storage (custom variables)](#12-data-storage-custom-variables)
13. [Webhooks, IFTTT and API requests](#13-webhooks-ifttt-and-api-requests)
14. [Built-in modules](#14-built-in-modules)
15. [Free vs Premium vs Priority Hosting](#15-free-vs-premium-vs-priority-hosting)
16. [Updates / changelog](#16-updates--changelog)
17. [Known gaps](#17-known-gaps)

---

## 1. What BotGhost is

- A **no-code Discord bot maker**: you build bot behaviour with connected **blocks** in a visual builder, and BotGhost **hosts the bot 24/7** (free and Premium).
- Two layers:
  1. **Modules**: pre-built, configurable features (Tickets, Welcomer, Moderation, Leveling, Music, etc.).
  2. **Custom Commands & Custom Events**: your own logic built from Actions, Options and Conditions.
- Extras: Card Studio (image cards), Marketplace (community packs), BotPanel (a website for your bot, beta), Collab (shared access to a bot), Data Storage (persistent variables), Version History (Priority Hosting).

---

## 2. Can and can't do

### Can do

- Slash commands, **User commands and Message commands** (context menu), subcommands, **commands that also work in the bot's DMs** (since 22 Sep), buttons, select menus, forms (modals) with 11 field types, Components V2 messages, embeds, paged messages.
- React to ~100 server events (joins, leaves, messages, reactions, voice, roles, channels, threads, boosts, polls, AutoMod, audit log, scheduled events, stages, stickers, music, etc.).
- Run on a **schedule or interval** (Timed Events; minimum interval is 10 seconds), or **do things later** (Wait with Continue later, Do This Later, Undo after a set time, 1 minute to 90 days, survives bot restarts).
- **Send API requests** (GET, POST, PUT, PATCH, DELETE, HEAD, with timeout, up to 3 retries and authentication) and use the response as variables; **test them from the canvas**.
- Receive **inbound webhooks** (POST to the BotGhost API) and **IFTTT** triggers.
- Store persistent data: text, numbers, collections, objects and **collections of objects**, scoped globally, per server, per user or per channel.
- Branching (If / Else, permission, chance, channel, role, user, time, invite, premium conditions), **loops** (counted, over members/lists/items, and while loops up to 250 rounds), waits, delayed actions, per-option branches on select menus.
- Manage the server: kick, ban, timeout, nickname, purge (up to 1,000), roles, channels (including forum channels), threads, forum posts and tags, scheduled events, invites, emojis (server and bot's own), AutoMod rules, pause invites/DMs.
- Voice and music (Premium): player control, queue, filters, search, volume 0 to 200, loop modes.
- Generate **image cards** (Card Studio, Make an Image Card block).
- Control the bot itself: presence (Online / Idle / DND / Invisible), status text and types, stop/restart the bot from a block.
- Debugging: Playbacks (step-by-step run replay on the canvas), Errors page, Log a Line block, Check Before It Breaks, Problems list, undo history.

### Can't do / limits

- **No custom code execution, and that won't change.** BotGhost is block-based by design. There is no way to run your own JavaScript or Python. (Confirmed by the account owner; the docs only describe building "without a single line of code".)
- **Options only exist in commands**, not in events. Events also can't use conditions that need a user trigger unless a button or select menu is in the event (e.g. a **User Condition** in a Timed Event has no user).
- **A command can't share a name with a subcommand category.** If you have `/item add` and `/item remove`, you can't also have `/item`. Max **25 subcommands** per command.
- **A loop inside another loop is not allowed** (the builder's save checks block it; noted as "never worked").
- **Run Equation on Variable can't be used on plain collections** (docs). It can do maths on one key of an item in a collection of objects.
- **Collection of objects:** up to **1,000 items**, each with up to **50 keys**.
- **Forms:** a Discord form shows up to **5 fields** (Header Text counts as one). A form can only open as a command's first reply. File links from uploads expire after about a day.
- **Free-plan caps:** 1 bot, up to 5 servers, 3 custom commands, 3 custom events, 500 Data Storage calls per month (BotGhost's own modules don't count).
- **Premium-only** (examples): all Music actions, Make an Image Card (free inside the Welcomer), Change the Bot's Status text and the Status Message editor, bot name/picture/banner/bio per server via the nickname block, Discord AutoMod module, Auto-React, Sticky Roles, Statistic Channels, Emoji Manager, Polls, Media Channels, Sticky Messages, ChatGPT, Image Generation, Roblox Verification, Temp Voice Channels, Suggestions, Question Of The Day, Translation. Version History needs **Priority Hosting**. See [section 15](#15-free-vs-premium-vs-priority-hosting).
- **Transcript** action: up to 1000 messages.
- **In a DM**, blocks that need a server (roles, channels, kick, ban, timeout, per-server variables) go to the error handler. Variables only work in DMs when "Separate values in each server" is off for them.
- **Stop/Restart the Bot** blocks: one power action per bot every 5 minutes.
- **Message events:** your own bot's messages never trigger **When a new message is sent**. A webhook your bot posted through in the last 30 minutes doesn't either. If one bot or webhook triggers it more than 10 times in 10 seconds in a channel, its messages there are ignored for 30 seconds.
- **Invite rewards:** Discord's rules forbid rewarding people for invites; the docs warn not to use invite-count events to hand out roles, prizes or perks.
- **Webhook events** need a server ID set as the event's base.
- **Discord's 3-second reply rule:** a command that finishes without replying shows as "thinking..."; the builder warns about it.
- **Collaborators:** max 10 collaborators, 10 pending invites, 10 saved roles per bot.
- **Version History:** 30 days, up to 20 versions per command/event, up to 1,000 per bot; module-owned commands and events are excluded.
- **Discord limits still apply** (permissions, role hierarchy, rate limits, daily command creation limit). BotGhost shows these as plain-language errors.
- **Bot token** is required and must never be shared; reset it in the Developer Portal if leaked.

---

## 3. Setup

1. **Discord Developer Portal** → New Application → give it a name → **Bot** tab → **Reset Token** and copy it (treat it like a password).
2. Enable the three **Privileged Gateway Intents** (Presence, Server Members, Message Content). Since 17 Sep, BotGhost's setup turns these on for you, but older docs still describe doing it by hand.
3. Go to botghost.com → **Create a Bot** → log in (Google, Apple, Twitter/X or email; the method is permanently tied to your account) → **Authorize**.
4. Follow the 7-step setup, pasting the **Bot Token** in the last step. New bots go online as soon as setup finishes (free plan: as long as no other free bot of yours is online).
5. Invite the bot to your server and configure modules in the dashboard.

If the token leaks: **Regenerate** it in the Developer Portal immediately and use the new one.

---

## 4. Builder concepts

The command/event builder is a **tree** of blocks starting from the main **yellow block**.

| Block colour | Type | Purpose |
|---|---|---|
| Yellow | Start | Command or event settings (name, description, cooldown, permissions, event type) |
| Blue | **Actions** | Do things (send messages, set variables, API calls, manage server) |
| Green | **Conditions** | Compare values and branch the tree |
| Purple | **Options** | User inputs for commands (auto-connected, commands only) |
| Red | Error Handler | Catches errors in older commands; new commands use **When it fails** |

- Blocks run **in the order they are connected**, starting at the yellow block.
- **Connect blocks:** desktop: press and hold the top circle and drag to the target block (since 29 Sep, dropping anywhere on a block connects it). Mobile: tap the top circle, then the target.
- **Layout (29 Sep):** blocks lay themselves out as a tree (or Graph) with spacing and branch-order settings; **Organize blocks** re-lays them out. Commands with more than 300 blocks switch to simpler lines; only on-screen blocks are drawn.
- **Building faster:** the **+** under the last block, **next step chips**, blocks that auto-fill from blocks above, **From a block** pickers, link pills and link lines, readable result names (`{ticket_channel}`), safer deleting.
- **Organising:** collapse under any block, **Groups** (`Ctrl+G`; groups inside groups), **Find a block** (`Ctrl+Shift+F`), multi-select, right-click menu, highlight path, Labels, helper text, **Note** block, canvas search (`Ctrl+F`).
- **Saving:** **Problems** list with **Fix next**, undo/redo history (`Ctrl+Z`, `Ctrl+Shift+Z`/`Ctrl+Y`), **Changed**/**New** tags, **Not connected** labels, **Discard**, unsaved-changes warning.
- **Sidebar sections:** blocks (options / actions / conditions), Variables, Error Logs, list of commands or events, Timed Events, Templates.
- **Sharing:** share codes, templates (with folders), collab links, Marketplace packs, Import a command.
- **Message builders:** a normal Message Builder (text and embeds) and a Components V2 Message Builder, each with 28 templates, Copy JSON / Paste JSON (Discohook etc.).
- **Debugging:** **Playbacks** replay runs on the canvas, **Follow Variables**, **Last Run Values**, **Check Before It Breaks**, **Show Errors on Blocks**, **Fix It For Me**, **Log a Line**, error **Ignore/Mute**.
- **Builder Settings** can switch every new builder feature off; **Reset to Defaults** restores everything. **Classic Variable Formats** shows the older variable styles.

---

## 5. Commands

Created in the dashboard under **Custom Commands** → **Command Builder**. A new command starts with **Command Setup** (type, trigger, description, where it can be used) and a starter reply.

### Command types
Slash commands, **User commands** and **Message commands** (right-click context menu).

### General settings (yellow block)

| Setting | Function |
|---|---|
| Name / description | Unique name and description (required) |
| **Where it can be used** | **Servers only** (default) or **Servers and the bot's DMs** (since 22 Sep) |
| Hide bot's replies | Replies visible only to the person who ran it |
| Cooldown | Per user or whole server, in seconds/minutes/hours; can use a **number variable**; has an **On cooldown** point and a custom cooldown message (`{cooldown_left}`, `{cooldown_ends}`); cooldowns of a minute or more survive restarts |
| Permissions | Allowed roles, banned roles, required permissions, banned channels, **Allowed channels** (only works in those channels/categories and threads), and **Hide from members without the required permissions** |

### Subcommands
Put the category name and a space before the command name in the trigger (e.g. `economy balance`). Up to **25 subcommands** per command. A command can't share the name of a subcommand category.

### Other
- Option choices can have a **label and their own value**.
- Commands list: A to Z sort, enabled/disabled filter, **Failing** chip for commands erroring in Discord, groups with variable counts.
- New commands show in Discord straight away (no refresh) for bots made since 21 Sep in up to 10 servers; commands that also work in DMs still need a refresh.

---

## 6. Options

Purple blocks. Fill-in fields shown when the command runs. Referenced anywhere in the command as `{option_optionname}`.

| Option | Input |
|---|---|
| Text Option | Text value (supports **Autocomplete**, including a time zone list) |
| Number Option | Number value |
| User Option | Pick a server member |
| Channel Option | Pick a channel |
| Role Option | Pick a role |
| Choice Option | True / false dropdown |
| Attachment Option | Upload a file (name, extension, size, type variables) |
| Music Smart Search Option | Let users search music tracks |

Notes: options are **commands only**; they are not required in a command; new options start as **required** (can be turned off in Builder Settings).

---

## 7. Conditions

Green blocks that split the tree into branches. Conditions read like sentences and each check becomes its own branch on the canvas.

| Condition | What it checks |
|---|---|
| **If / Else** (formerly Comparison Condition) | Compares values/variables in three steps (what to check, your checks, what if more than one is true); **And also** checks; **Matches pattern** / **Does not match pattern**; time checks (**Is before**, **Is after**); **Advanced** switch restores classic fields; branch labels |
| Permission Condition | Whether a user has any of the chosen permissions |
| Chance Condition | Percent chance branches (**+ Branch** splits chances evenly) |
| Channel Condition | Whether the trigger happened in a chosen channel |
| Role Condition | Whether a user has a role (**Has any / all / none of them**) |
| User Condition | Which user ran the command, triggered the event or used the last button/menu; **Their account** checks account age, time in server, profile picture, bot or not, rules accepted, Onboarding finished, been here before, name flagged by AutoMod |
| Invite Condition | Whether a join is a real invite (account age, profile picture, self invites, bursts), with the reason |
| Premium Check Condition | Runs different actions depending on whether the bot has Premium |
| Time Condition | Run blocks only on some days, hours or dates in the server's time zone |
| Currency / Item / Custom Variable / Options conditions | Redone in the 29 Sep builder update (details not read) |

---

## 8. Actions

Blue blocks. Categories and blocks found in the docs and release posts:

### Message actions
- **Send or Edit a Message**: customisable message as a reply, to a channel, or as a DM; buttons and select menus; edit an earlier bot message; **Forward a message**; **Show typing first**; **Send it as someone**; **Bundle quick edits**; **Add a line under the message**; Components V2; **Pages**; delete after a delay, unpin, remove reactions, publish.
- **Edit a Button or Select Menu**: pick the message and click the real components to change them.
- **Send a Form** (Forms V2): see [Forms](#forms-v2) below.
- **Delete a Message**, **Publish a Message**, **React to a Message**, **Pin a Message** (message pickers show previews).
- **Create a Transcript**: up to 1000 messages.
- **Go to Page**: change a paged message in place (next, previous, jump, skip, loop, back to another message). Pages are written under **Advanced** in Send or Edit a Message; `{page}` and `{page_count}` available.

#### Forms V2
11 field types: **Text Input**, **Dropdown** (up to 25 options), **User Select**, **Role Select**, **Channel Select**, **Mentionable Select**, **File Upload** (up to 10 files), **Checkbox**, **Multiple Choice** (up to 10 choices, Maximum Selections), **Single Choice** (2 to 10 choices), **Header Text**. Answers come back as `{formname.fieldname}` with extras like `.mentions`, `.names`, `.labels`, `.length`; `{formname.form_failed}` for the error path; file uploads as `{form.file.1}`, `{form.file.2}`. Hidden can be set on any field type (and by variable). Limit: 5 fields per form.

### Buttons and select menus
- **Who can press it**: anyone, only the command user, certain roles, or chosen members; others go down a **Not allowed** point.
- **Press limit** (total or per person) and **use limit** on menus; variables `{button_presses}`, `{presses_left}`, `{my_presses}`, `{my_presses_left}`.
- **Cooldown** per button with an **On cooldown** point.
- **Option branches** on select menus (each option runs its own blocks; role/channel/user/mentionable menus get branches for chosen picks and an **Any other** branch).
- **Turn off after a time** (1 minute to 7 days), **Hide this button**, **Picked at the start**.

### Custom variable actions
- **Set Variable**: set or change a custom variable (**Add to the start**, **Change a list in a key**, **How Many Times**, **Add every item of another list**, merge a JSON object, set to a time, **reset the value after a set time**). On a **Collection of objects**: add an item, set/remove a key, remove an item, clear the list, by position or by a key's value.
- **Run Equation on Variable**: numeric maths (**Add**, **Take away**, **Set to**, decimal places, round the result; add/take away a length of time).
- **Delete Variable**: reset to default; clear several at once; **Every property that starts with**.
- Date/time and cooldown variable operations (Now, In some time, On a date, Next, Move it, Clear it).

### API actions
- **Send an API Request**: GET, POST, PUT, PATCH, DELETE, HEAD to external sites; response available as variables; raw JSON body; **Test** button right on the block with **What you get back**; API templates (e.g. Roblox); timeout, up to 3 retries, authentication.
- **Execute an IFTTT Trigger**.

### Loop actions
- **Run a Loop**: counted loops; loops **over every member of the server, every member in a voice channel, every member with a value, every invite in the server, each item in a list** (`{item.name}`, `{item.price}`...); **while something is true** (up to 250 rounds, wait between rounds, `{loop_stopped_by}`).
- **Stop a Loop**: break out and trigger blocks under "After loop".
- Loop variables: `{loop_count}`, `{loop_index}`, `{loop_member_id}`, `{loop_stopped_by}`.

### Voice actions
Join a Voice Channel, Leave a Voice Channel, Voice Move a Member, Voice Kick a Member, Voice Mute/Unmute a Member, Voice Deafen/Undeafen a Member. Only for users or the bot already in voice.

### Role actions
Add Roles, Remove Roles, Add Roles to All Users, Remove Roles from All Users, Create a role, Delete a role, Edit Role (emoji icons, colours by name, Keep/On/Off switches). The bot needs **Manage Roles** and its role must sit above the targets.

### Channel actions
Create a channel (any type including **Forum Channel**, **Copy from a channel**, quick permission setups, slowmode, user limit, bitrate, NSFW), Edit a channel, Delete a channel.

### Thread and forum actions
Create a Thread, Edit a Thread, Delete a Thread, **Add Tags to a Forum Post**, **Remove Tags from a Forum Post** (replace all / remove all), **Close or Reopen a Forum Post** (close, reopen, lock, unlock).

### Scheduled event actions (13 Sep)
Create a Scheduled Event (voice, stage or external; date/time picker, repeat, cover image, optional invite link), Edit a Scheduled Event, Start / End / Cancel a Scheduled Event, Delete a Scheduled Event, Get a Scheduled Event (by ID, name, next upcoming or active; include interested users). Result variable `scheduled_event` (`.url`, `.id`, `.success`, `.error`). Bot needs **Manage Events** to edit/start/end/cancel/delete, **Create Events** to create. Start times must be in the future; external events need a Location and end time.

### Server actions
Kick a member, Ban a member (ban by user ID even if they left; **Delete their recent messages** up to 7 days; **Afterwards**: keep banned / unban straight away / unban after a set time), Timeout a member, Change a member's nickname (bot's own name/picture/banner/bio per server is Premium), Purge messages (up to 1,000; filter by user, bots, text, pattern, before/after a message), Leave Server, Create Server Invite (**Counts for**, **Roles they get**), Get Invite Details, Delete an Invite, Change Invite Counts, Pause Invites or DMs (up to 24 hours), Add or Edit an AutoMod Rule (keyword rules), Create / Delete an Emoji (server or bot's own).

### Music actions (Premium)
Create Music Player, Add to Queue, Play Queue, Pause Music, Resume Music, Stop Music, Disconnect from Voice, Skip Track, Set Track Position / Seek, Set Volume (0 to 200), Set Loop Mode (none / track / queue), Set AutoLeave, Replay Track, Remove from Queue, Shuffle Queue, Apply Audio Filter (bassboost, nightcore, vaporwave, 8d, custom pitch/speed/equalizer), Clear Filters, Search Tracks, Play Previous Track.

### Other actions
- **Wait before running another action** (milliseconds to hours; **Continue later** runs blocks under **Later** after 1 minute to 90 days, even through restarts), **Do This Later**, **Cancel a Later Job** (via Job ID).
- **Undo after a set time** on 16 blocks (1 minute to 90 days): take roles away again, unban, restore a nickname, delete a channel/role/thread/message, unpin, remove reactions, reset a variable. Gives an **After** point, `{undo_at}`, `{undo_worked}`.
- **Manipulate some text**: text functions, **Format a Number**, **Read a Length of Time**, **Look up in a table**, date formatting and parts, title case, slug, pad, URL and Base64 encoding.
- **Send an error log message**, **Set a unique variable** (one execution only), **Change the Bot's Status** (presence free; status text Premium), **Stop the Bot** / **Restart the Bot**, **Note**, **Log a Line**, **Trigger a Custom Event**.
- **Make an Image Card** (Card Studio; Premium, free inside the Welcomer).
- Ticket blocks: Open a Ticket, Change a Ticket, Close a Ticket, Find a Ticket, Post a Ticket Panel.

### BotPanel actions
Reply to an inbox message, set an idea's status, answer a ban appeal, publish an update, get BotPanel details.

### Error handling
- **When it fails** (new commands): friendly reply, the reason or nothing, optional staff-channel alert, stop or continue.
- **Error Handler** (older commands): red block; `{error_reason}`, `{error_message}`, `{error_block}` work only below it.
- "Ignore this block's errors" hides errors; the bot still runs the block.

---

## 9. Events

Created under **Custom Events**. Pick an event type, then build actions and conditions. Give the event a nickname. **Run on a schedule** in the event picker sets up the timer for you.

**Blocks differ from commands:** no options; some conditions need a user trigger. Since 29 Sep, blocks in events know what the event carries (message, role, channel, member) and pick it for you.

### Special event families
- **Action Events**: pre-built events that combine several actions in one block.
- **Timed Events**: schedule (e.g. every Monday 12:00 PM) or interval (every X seconds/minutes/hours/days, **minimum 10 seconds**). Time zone configurable; **Run now** and a countdown to the next run.
- **IFTTT Events**, **Webhook Events** (see section 13).
- **When triggered by a block**: started by the **Trigger a Custom Event** block.

### Discord events
| Category | Events |
|---|---|
| Application | Application command permissions updated |
| Audit | Audit log entry created |
| Auto Moderation | Action executed; rule created / deleted / updated |
| Boost | Member boosts; member unboosts; boost level up / down |
| Bot | Bot joins a server; leaves a server; starts or restarts; custom variable's value changes (also fires for BotPanel dashboard changes); bot updated through the dashboard |
| Channel | Created; deleted; updated; permissions updated; topic updated; pins updated |
| Invite | Invite created; invite deleted; someone's invite count changes |
| Member / guild | New user joins; banned; unbanned; leaves or is kicked; role added / removed; member updated; nickname change; status change; guild features updated; ownership transferred; became / lost Partner; guild name changed; AFK channel set / removed; banner added / removed; passes membership screening; integrations updated |
| Message | New message (can also run on other bots and on webhook messages); updated/edited; deleted; pinned; user starts typing; **reaction count on a message changes** |
| Poll | User votes; user removes vote |
| Reaction | Added; removed; all removed; a specific reaction removed |
| Role | Created; updated; deleted |
| Scheduled events | Created; updated; deleted; user joins; user leaves; **starts; ends; cancelled** (13 Sep; variables `{event_name}`, `{event_url}`) |
| Stage | Instance created; deleted; updated |
| Sticker | Created; deleted; updated |
| Thread / forum | Thread created; deleted; updated; lists synced; members updated; a member updated |
| Voice | Joins; switches; leaves; starts/stops streaming; server mute/unmute/deafen/undeafen; self mute/unmute/deafen/undeafen; voice server updated |
| Ticket | Five ticket events from the rebuilt Tickets module |
| BotPanel | **When an application is sent**; **When an application is decided** |
| YouTube / Twitch | Action events (e.g. YouTube video upload) |

### Music events
- **Track:** starts, finishes, queue finishes, error, stuck.
- **Player controls:** started, paused, resumed, skipped, seek, shuffled, stopped.
- **Queue:** track added, track removed.
- **Settings:** AutoPlay toggled, AutoLeave toggled, volume changed, loop mode changed.
- **Connection:** connects, disconnects, moved, auto-leaves due to inactivity.
- **System:** player created, destroyed, switches Lavalink node, WebSocket closes, state updates (fires frequently).
- **Other:** audio filters changed, resuming, resumed, mute and deaf changes, a user joins or leaves the voice channel with the bot.

### Event-specific variables
Vary by event; open the variable picker (clipboard icon). Documented sets:

**"Find the invite they used"** (on **When a new user joins**, off by default, needs **Manage Server**): `{event_invite_code}`, `{event_inviter_id}`, `{event_inviter_mention}`, `{event_inviter_name}`, `{event_invite_uses}`, `{event_invite_channel_id}`, `{event_join_type}` (invite, personal, campaign, vanity, no_inviter, bot, guest, unknown), `{event_join_type_text}`, `{event_invite_campaign}`, `{event_invite_problem}` (no_permission, too_close, no_change, just_started), `{event_inviter_total}`, `{event_member_rejoined}`.

**On leave / kick:** `{event_member_joined_at}`, `{event_member_time_in_server}`, `{event_member_time_in_server_seconds}`, `{event_left_inviter_id}`, `{event_left_inviter_mention}`, `{event_left_join_type}`, `{event_left_invite_code}`, `{event_left_counted}` (real, fake, rejoin, pending, not_counted, or empty).

**When someone's invite count changes:** `{event_invites_member_id}`, `{event_invites_mention}`, `{event_invites_before}`, `{event_invites_after}`, `{event_invites_change}`, `{event_invites_reason}` (join, fake, leave, rejoin, bonus, set, reset, import), `{event_invites_joined_id}`, `{event_invites_by}`, `{event_invites_note}`.

**Welcomer join/leave variables:** `{member_number_ordinal}`, `{inviter_name}`, `{inviter_invites}`, `{times_joined}`, `{leave_reason}`, `{welcome_message_link}`.

---

## 10. Variables

Variables are written in curly braces and usable in almost any field of actions and conditions. The picker (clipboard icon, or type `{`) shows what's available for the current block and changes with the action, custom variables, API calls and event type. Since 29 Sep, typing `{` opens a list (your variables first, then options, values from blocks above, then built-ins), member variables ask whose value to use, and unknown variables are flagged before you save.

### 10.1 Targeting

Add `[ ]` at the end of a variable to target a specific user, channel, role or server.

| Target type | Syntax examples |
|---|---|
| Plain ID | `{user_icon[136327647792726016]}`, `{channel_name[1021852614725480448]}` |
| Option (commands only; type must match) | `{user_icon[option_user]}`, `{channel_name[option_channel]}` (no braces, prefixed `option_`) |
| Variable containing an ID (include braces) | `{user_icon[{bot_id}]}`, `{channel_name[{BGVAR_my_custom_variable}]}`, `{user_joinedAt[{api.response.id}]}` |

**Object variables put the brackets before the first dot:** `{Channel[ID].name}`, not `{Channel.name[ID]}`.

### 10.2 Basic variables

"Targets" = supports a `[target]`.

| Variable | Returns | Targets |
|---|---|---|
| `{user}` | Mention of the user | no |
| `{server}` | Server name | no |
| `{channel}` | Mention of the channel | no |
| `{^ROLE NAME}` | Mention of a role by name | no |
| `{#CHANNEL NAME}` | Mention of a channel by name | no |
| `{channel_name}` | Channel name | yes |
| `{channel_type}` | Channel type (e.g. GUILD_TEXT) | yes |
| `{channel_id}` | Channel ID | no |
| `{first_channel_id}` | First channel ID of the server | yes |
| `{server_members}` | Server member count | yes |
| `{server_icon}` | URL to server icon | yes |
| `{server_id}` | Server ID | no |
| `{server_owner}` | Mention of server owner | yes |
| `{server_owner_id}` | ID of server owner | yes |
| `{user_icon}` | User's avatar | yes |
| `{user_name}` | Username | yes |
| `{user_id}` | User ID | yes |
| `{user_tag}` | User tag | yes |
| `{user_discriminator}` | Discriminator | yes |
| `{user_createdAt}` | Account creation date | yes |
| `{user_joined}` | Date they joined the server | yes |
| `{user_displayName}` | Display name | yes |
| `{user_status}` | Status (e.g. online) | yes |
| `{user_role_ids}` | Role IDs, comma-separated; excludes @everyone and Discord-managed bot/booster roles; empty if not in server | yes |
| `{random[min,max]}` | Random number between min and max | no |
| `{isNumber(TEXT)}` | true/false: is text a number | no |
| `{randomCharacters(3)}` | Random characters; `{randomCharacters(6, readable)}` avoids look-alike characters | no |
| `{charCount(TEXT)}` | Character count | no |
| `{isBot}` | Is the user a bot | yes |
| `{bot_serverCount}` | Bot's server count | no |
| `{user_name_encoded}` | URL-encoded user name | yes |
| `{time_now}` | Discord relative timestamp now (`<t:...:R>`) | no |
| `{time_ahead_h_HOURS}` / `{time_ahead_m_MINS}` | Timestamp N hours / minutes ahead | no |
| `{time_now_unix}` | Unix timestamp now | no |
| `{time_ahead_unix_h_HOURS}` / `_m_MINS` / `_s_SECS` | Unix timestamp N hours / minutes / seconds ahead | no |
| `{encode_text[TEXT]}` | URL-encoded text | no |
| `{ISO_to_UNIX[Timestamp]}` / `{UNIX_to_ISO[Timestamp]}` | Convert between ISO and Unix | no |
| `{HEX_to_DECIMAL[HEX]}` | Hex colour to decimal | no |
| `{solve_equation[1+1]}` | Solve maths; `{math[...]}` and `{solve[...]}` are shorter aliases. See [10.9](#109-math-expression-syntax) | no |
| `{previous_numbers(10)}` | All numbers before the given number | no |
| `{numberWithCommas[1000000]}` / `{numberWithDots[1000000]}` | 1,000,000 / 1.000.000 | no |
| `{bot_id}` | Bot ID | no |
| `{hasRole([ROLE_ARRAY])}` | Does the user have the role(s) | yes |
| `{isChannel([CHANNEL_ARRAY])}` | Is this action in the channel(s) | yes |
| `{subString(Hello World),[0,5]}` | Substring | no |
| `{toUpperCase(hello)}` / `{toLowerCase(HELLO)}` | Change case | no |
| `{escape_characters[TEXT]}` | Escape text for API requests | no |
| `{websocket_ping}` | Bot ping | no |
| `{interaction_id}` / `{interaction_custom_id}` / `{interaction_token}` | Interaction details (for API replies, buttons/menus) | no |
| `{ignoreVariables[{x}]}` | Don't resolve variables inside the brackets | no |
| `{null}` | Null (for comparisons) | no |
| `{command_context}` | `server` or `dm` | no |
| `{mutual_server_id}` | A server the member shares with the bot (for DM commands), or empty | no |
| `{user_account_age_days}` | Account age in days | |
| `{user_voice_channel_id}`, `{user_voice_flags}`, `{voice_channel_humans[CHANNEL_ID]}` | Voice details | |
| `{user_is_booster}`, `{user_timed_out}` | Booster / timeout status | |
| `{channel_parent_id}`, `{server_afk_channel_id}` | Channel parent / AFK channel | |
| `{user_locale}`, `{server_locale}` | Locale values | |
| `{command_list}`, `{printSomeValues}` | Command list; print some values | |
| `{leaderboard_list[...]}` | Leaderboard data | |
| `{bot_power_result}`, `{bot_power_retry_in}` | Result of Stop/Restart the Bot | |

Notes: `{time_now}` and `{time_ahead_...}` count from when the command runs. For a fixed date/time, make a Discord timestamp code and paste it into the message. For saved times use `<t:{BGVAR_yourvariable}:R>`.

### 10.3 Collection / array variables

| Variable | Returns |
|---|---|
| `{lowestValue({BGVAR_collection})}` | Lowest value |
| `{highestValue({BGVAR_collection})}` | Highest numerical value |
| `{lengthOfCollection({BGVAR_collection})}` | Length |
| `{valueAtPosition({BGVAR_collection}),[2]}` | Value at position (starts at 0) |
| `{positionOfValue({BGVAR_collection}),[hello]}` | Position of a value |
| `{collectionCharacterLength({BGVAR_collection})}` | Total character length |
| `{printAllValues({BGVAR_collection}),[Hello $value]}` | Print all values; `$value` and `$index` are filled in everywhere they appear |
| `{getRandomFromCollection({BGVAR_collection})}` | Random value |

**List words (newer left-to-right style, since 21 Sep):** `{BGVAR_name.length}`, `{BGVAR_name.0}` (first item), `{BGVAR_name.each[...]}`, `.each.10[...]` (first 10), `.each.10.2[...]` (next 10). Since 23 Sep these also work on list variables held inside a command, not just Data Storage collections.

### 10.4 Leaderboard and number words (21 Sep onward)

For number variables that every member has (coins, XP, etc.):

| Variable | Gives |
|---|---|
| `{BGVAR_coins.leaderboard.10}` | A finished top 10, one member per line (up to 25) |
| `{BGVAR_coins.leaderboard.10.{page}}` | One page of 10, with Go to Page buttons |
| `{BGVAR_coins.top.1.member}` | ID of the member in 1st place (wrap in `<@` `>` to mention) |
| `{BGVAR_coins.rank}` | Rank of whoever ran the command |
| `{BGVAR_coins.top-percent}` | For "you're in the top 5%" messages |
| `{BGVAR_coins.formatted}` | Number with commas (works on any number) |

Leaderboard places and ranks start at 1; list positions start at 0. Older variables such as `getHighestUser` and `printAllValues` still work; **Classic Variable Formats** in Builder Settings shows them in the picker.

### 10.5 Invite variables

Work in any command or event, with or without the Invite Tracker. `ID` can be a user ID, mention or user option (defaults to whoever ran it).

| Variable | Gives |
|---|---|
| `{user_invites}` / `{user_invites[ID]}` | Invite total; add `.total`, `.regular`, `.left`, `.fake`, `.bonus`, `.rejoins`, `.rank` |
| `{user_invites_period[ID\|PERIOD]}` | Invites in a period: `week`, `month`, `days_30`, `season`, `all`, `from_YYYYMMDD_to_YYYYMMDD` |
| `{user_inviter[ID]}` | ID of who invited them |
| `{user_inviter_mention[ID]}` | Inviter as mention |
| `{user_join_type[ID]}` | invite, personal, campaign, vanity, no_inviter, bot, guest, unknown |
| `{user_invited_list[ID\|COUNT]}` | Last COUNT people they invited (default 10) |
| `{invites_top[COUNT\|PAGE\|PERIOD]}` | Ready-made board; add `\|here` to skip members who left |
| `{invites_list[COUNT\|PAGE\|PERIOD]}` | Board as a list for a Card Studio Grid layer |
| `{invite_code_stats[CODE]}` | Joins via a code; add `.joins`, `.here`, `.left`, `.fake`, `.counts_for` |
| `{invites_server[PERIOD]}` | Server joins in a period; add `.invite`, `.personal`, `.campaign`, `.vanity`, `.no_inviter`, `.bot`, `.guest`, `.unknown`, `.total` |

Boards and periods can be up to a minute behind; a member's own counts are always current.

### 10.6 Music variables

Objects (accessed like object variables): `MusicPlayer`, `MusicCurrentTrack`, `MusicQueue`, `MusicSearchResult` (e.g. `{MusicQueue.tracks[0].title}`, `{MusicSearchResult[0].title}`, `{MusicSearchResult.query}`).

Plain variables:
`{music_search_formatted_list}`, `{music_search_status}`, `{music_search_results_length}`, `{music_search_query}`, `{music_current_track_title}`, `{music_current_track_author}`, `{music_current_track_url}`, `{music_current_track_requester}`, `{music_current_duration_formatted}`, `{music_current_duration_total}`, `{music_current_position_formatted}`, `{music_remaining_time_formatted}`, `{music_position_percentage}`, `{music_position_formatted_with_duration}`, `{music_queue_length}`, `{music_queue_next_track}`, `{music_queue_next_track_author}`, `{music_queue_total_duration_formatted}`, `{music_queue_is_empty}`, `{music_queue_formatted_list}`, `{music_queue_list}`, `{music_search_results_list}`, `{music_is_playing}`, `{music_is_paused}`, `{music_is_connected}`, `{music_is_ready}`, `{music_loop_mode_text}`, `{music_volume_percentage}`, `{music_autoplay_status}`, `{music_autoleave_status}`.

### 10.7 Error variables

`{error_reason}`, `{error_message}`, `{error_block}`: usable with the error handler block or success/error handles.

### 10.8 Other variable families

| Family | Notes |
|---|---|
| Event variables | Depend on the event type (webhooks and IFTTT have their own) |
| Data storage variables | `{BGVAR_name}` for each custom variable you create |
| Form variables | `{formname.fieldname}` plus `.mentions`, `.names`, `.labels`, `.length`; `{form.file.N}` |
| API response variables | From Send an API Request, e.g. `{api.response.id}`; use **What you get back** after a test |
| Error handler variables | Only below the red Error Handler block |
| Option variables | `{option_optionname}`; attachment options also give name, extension, size, type variables |
| Unique variables | From Set a unique variable; exist for one execution only |
| Button / menu variables | `{button_presses}`, `{presses_left}`, `{my_presses}`, `{my_presses_left}`, `{cooldown_left}`, `{cooldown_ends}`, `{page}`, `{page_count}` |
| Later / undo variables | `{later_at}`, `{undo_at}`, `{undo_worked}` |
| Loop variables | `{loop_count}`, `{loop_index}`, `{loop_member_id}`, `{loop_stopped_by}`, `{item.key}` in item loops |
| Created channel / thread variables | Name, ID, type of created or edited channel/thread |
| Scheduled event variables | `{scheduled_event.url}`, `.id`, `.success`, `.error`; events give `{event_name}`, `{event_url}` |
| Invite creation variables | Codes from a created invite |
| Manipulate some text variables | Name you choose; holds the result |
| Image Cards | Card from each Make an Image Card block, as `{card}` |
| Message detail variables | Text, author, pictures, reply, attachment sizes for message events, reaction count changes and message commands |

### 10.9 Math expression syntax

These functions are undocumented by BotGhost. The account owner confirmed them by probing the variable directly.

All of these go inside a BotGhost math variable. The three names do the same job:

- `{math[1 + 1]}`
- `{solve[1 + 1]}`
- `{solve_equation[1 + 1]}`

In the examples below, `->` means "gives". Decimals marked `≈` are rounded.

#### Number methods

| Syntax | Result | Notes |
|---|---|---|
| `number("67")` | `67` | Turns numeric text (in quotes) into a number (without quotes) |
| `(67).toString(2)` | `"1000011"` | Gives text, so it errors on its own. Wrap it in `number()` to work around this. That reads the digits as the decimal number 1000011; it doesn't convert back to 67 |
| `(67).valueOf()` | `67` | Returns the same number |

#### Conditionals

##### Ternary

`condition ? ifTrue : ifFalse`

The condition left of `?` must give a single true/false value. On the right, the part before `:` is used when it is true, and the part after when it is false.

- `true ? 1 : 0` -> `1`
- `1 > 2 ? 1 : 0` -> `0` (1 is not greater than 2)

##### Multiple conditions

- `and`: true only if both sides are true. `true and false ? 1 : 0` -> `0`
- `or`: true if at least one side is true. `false or true ? 1 : 0` -> `1`

##### Number checks

These return true/false and can be used as a ternary condition.

| Syntax | Result | Checks |
|---|---|---|
| `isFinite(67)` | `true` | Is the number finite |
| `isInteger(6.7)` | `false` | Is it a whole number |
| `isNaN(NaN)` | `true` | Is it NaN (useful for validating number variables) |

#### Math

##### Rounding

| Syntax | Result | Does |
|---|---|---|
| `round(6.7)` | `7` | Rounds to the nearest whole number |
| `floor(6.7)` | `6` | Rounds down |
| `ceil(6.7)` | `7` | Rounds up |

##### Arithmetic, roots and powers

| Syntax | Result | Does |
|---|---|---|
| `abs(-67)` | `67` | Absolute (positive) value |
| `sign(67)` | `1` | Sign of the number: `1`, `-1`, `0`, `-0` or `NaN` |
| `pow(6, 7)` | `279936` | 6 to the power of 7 |
| `sqrt(9)` | `3` | Square root |
| `cbrt(64)` | `4` | Cube root |
| `hypot(9, 4, 16, 19)` | `≈26.72` | Square root of the sum of the squares |

##### Min, max, random

| Syntax | Result | Does |
|---|---|---|
| `max(6, 7)` | `7` | Largest number |
| `min(6, 7)` | `6` | Smallest number |
| `random()` | e.g. `0.67` | Random decimal from 0 (inclusive) to 1 (exclusive) |

##### Logarithms and exponentials

| Syntax | Result | Does |
|---|---|---|
| `exp(67)` | `e⁶⁷` | e to the power of 67 |
| `expm1(67)` | `e⁶⁷ - 1` | e to the power of 67, minus 1 |
| `log(67)` | `≈4.20` | Natural logarithm, ln(67) |
| `log1p(67)` | `≈4.22` | ln(1 + 67) |
| `log10(67)` | `≈1.83` | Base-10 logarithm |
| `log2(67)` | `≈6.07` | Base-2 logarithm |

##### Trigonometry and hyperbolics

- **Standard:** `sin(x)`, `cos(x)`, `tan(x)`
- **Inverse:** `asin(x)`, `acos(x)`, `atan(x)`, `atan2(y, x)` (angle from the X-axis to point (x, y))
- **Hyperbolic:** `sinh(x)`, `cosh(x)`, `tanh(x)`
- **Inverse hyperbolic:** `asinh(x)`, `acosh(x)`, `atanh(x)`

#### Constants

| Constant | Value | Meaning |
|---|---|---|
| `PI` | `≈3.14` | Pi |
| `E` | `≈2.72` | Euler's number |
| `Infinity` | `Infinity` | Infinity |
| `LN2` | `≈0.69` | Natural log of 2 |
| `LN10` | `≈2.30` | Natural log of 10 |
| `SQRT2` | `≈1.41` | Square root of 2 |
| `SQRT1_2` | `≈0.71` | Square root of 1/2 |

#### Bitwise operators

| Syntax | Result | Operator |
|---|---|---|
| `6 & 7` | `6` | AND |
| `6 \| 7` | `7` | OR |
| `134 >> 1` | `67` | Sign-propagating right shift |
| `67 << 32` | `67` | Left shift (in JavaScript the shift count wraps at 32, so this shifts by 0) |
| `135 >>> 1` | `67` | Zero-fill right shift |

---

## 11. Object variables (Discord objects)

Not to be confused with *Object* data-storage variables (section 12). These expose **discord.js** properties through dot notation (e.g. `{User[136327647792726016].username}`, `{Message.channel.name}`). They start with a **Capital letter**. All properties follow the discord.js docs for the class. In the variable picker, objects shown in green with "Available" need no ID (in a command `{User.username}` is whoever ran it and `{Guild}` is the current server); the rest need an ID. You can override a pre-set object with `[VALUE]`.

| Object | Example | discord.js class |
|---|---|---|
| Message | `{Message.author}` | Message |
| Guild | `{Guild.memberCount}` | Guild |
| Channel | `{Channel[1021852614725480448].url}` | Text / Forum / Thread / Media / Announcement / Voice / Stage channel, Category |
| Member | `{Member[{option_user}].roles}` | GuildMember |
| User | `{User.createdTimestamp}` | User |
| Role | `{Role[{option_role}].permissions}` | Role |
| Invite | `{Invite[{invite_code}].inviter}` | Invite |
| Sticker | `{Sticker.name}` | Sticker |
| AuditLogEntry | `{AuditLogEntry[{auditlogid.response.audit_log_entries.0.id}].actionType}` | GuildAuditLogsEntry |
| StageInstance | `{StageInstance.topic}` | StageInstance |
| AutoModerationRule | `{AutoModerationRule.triggerType}` | AutoModerationRule |
| AutoModerationActionExecution | `{AutoModerationActionExecution.matchedContent}` | AutoModerationActionExecution |
| Reaction | `{Reaction.count}` | MessageReaction |
| Emoji | `{Emoji[{Reaction.emoji}].createdTimestamp}` | Emoji |
| GuildScheduledEvent | `{GuildScheduledEvent[{option_event-id}].userCount}` | GuildScheduledEvent |
| GuildBan | `{GuildBan.reason}` | GuildBan |
| Presence | `{Presence.status}` | Presence |
| VoiceState | `{VoiceState.selfMute}` | VoiceState |
| MusicPlayer / MusicCurrentTrack / MusicQueue / MusicSearchResult | see 10.6 | Moonlink.js classes |

---

## 12. Data storage (custom variables)

Persistent variables managed in the **Data Storage** module (also visible in the builder's Variables tab). Referenced as `{BGVAR_variable_name}`.

### Variable types

| Type | Stores |
|---|---|
| Text | A text value |
| Number | A number |
| Collection | An ordered list (array) of values; positions start at 0. The Collections docs page says "text or numbers" |
| Object | A group of named properties (keys), e.g. a birthday with `day`, `month`, `year` |
| **Collection of objects** (21 Sep) | A list where **every item has its own keys**: a shop (name, price, stock), a warning log, a backpack for every member. Items don't all need the same keys. Up to **1,000 items**, each with up to **50 keys** |

### Scope

| Kind | Meaning | Global or server-specific? |
|---|---|---|
| Not user/channel specific | One value | yes |
| User specific | A different value per user | yes |
| Channel specific | A different value per channel | server only |

A user or channel variable can itself be text, number, collection, object or collection of objects. Each variable has a **default value** and a **group** (folder). Deleting a variable removes it from storage entirely, not just the value. Data Storage also supports multi-select delete (including "every one nothing uses"), created/changed dates, default values in exports, folders that note hidden module variables, and a **Problems check** that names the block using a variable.

### Starting points
- **41 ready ideas** under **Create a new variable** (Coins, Shop, Warning log, Counting game, ...), or **Start from scratch**.
- **How to use** on the Data Storage page and the variable picker show ready-to-click variables for each of your variables.

### Reading values

**Text / number:** `{BGVAR_example}`; user/channel variables use targeting: `{BGVAR_example[ID]}`.

**Collection:** `{BGVAR_collection}`, `{valueAtPosition({BGVAR_collection}),[2]}`, `{lengthOfCollection({BGVAR_collection})}`, or the newer `{BGVAR_collection.0}` / `.length`. Targeting: `{BGVAR_collection[user_id]}`. With no target, user collections return the value for whoever triggered the last interaction and channel collections for the channel it happened in.

**Object:** dot notation, `{BGVAR_object_variable.day}`. The same key name can be reused across different objects but not twice in the same object. Targeting: `{BGVAR_object_variable.day[option_user]}`, `{BGVAR_object_variable.day[{bot_id}]}`, `{BGVAR_object_variable.day[136327647792726016]}`.

**Collection of objects:** list, then item, then key: `{BGVAR_shop.0.name}` (first item's name) or find an item by one of its keys: `{BGVAR_shop[name=Potion].price}`.

**Leaderboards and ranks:** see section 10.4.

### Writing values

| Block | On collection | On object | On collection of objects |
|---|---|---|---|
| **Set Variable** | Set a value somewhere in the collection | Set a specific key | Add an item, set or remove a key, remove an item, clear the whole list; pick the item **By position** or **By a key's value**; **When the list is full, remove the oldest item** (rolling logs) |
| **Run Equation on Variable** | Not allowed | Set a key to the result of an equation | Maths on one key (e.g. take 1 off the Potion's stock) |
| **Delete Variable** | Delete a collection value | Delete one key or all keys | (Delete variable / clear list) |

New keys can be created during a command via Set Variable or Run Equation. Fill a collection of objects in on the page, or press **JSON** and paste a whole list. **Run a Loop** has **Each item in a list**, giving `{item.name}`, `{item.price}`, etc.

### Calls (free plan)

- Free bots get **500 calls per month** across all their free bots.
- 1 call per create or update **and** per retrieval in a response. Delete Variable uses none.
- Calls reset on the 1st of each month; stored data is not reset.
- Premium bots: unlimited.
- BotGhost's own modules don't count toward a free bot's limits (7 Nov 2026).

### Unique variables

For temporary data that lives only for one command/event execution, use **Set a unique variable** (an "Other action"). A **Check before it breaks** warning appears if a button reads a unique variable set only after its message.

---

## 13. Webhooks, IFTTT and API requests

### Inbound webhooks (BotGhost webhook, not a Discord webhook)

1. In the dashboard **Webhooks** module, name a webhook and click **Add Webhook Event** (an Event ID is generated).
2. Create a **Custom Event** and choose your webhook as the event type; set a **server ID** as the event's base.
3. Send:

```
POST https://api.botghost.com/webhook/{bot_id}/{event_id}
Authorization: <API_KEY from the Webhooks module>
Content-Type: application/json
```

Body (optional):

```json
{
  "variables": [
    { "name": "Score", "variable": "{score}", "value": "42" }
  ]
}
```

`variable` must start with `{` and end with `}`. Use those variables inside the event.

**Status codes:** 200 OK, 400 Bad Request, 401 Unauthorized, 404 Not Found, 405 Method Not Allowed, 429 Too Many Requests.

The API key is owner-visible and regeneratable; treat it like a password.

### Outbound API requests

Send an API Request supports GET, POST, PUT, PATCH, DELETE and HEAD, with timeout, up to 3 retries and authentication. Response data is exposed as `{api.response...}` variables; **Test** on the block lists **What you get back** as clickable variables. `{encode_text[...]}`, `{escape_characters[...]}` and `{user_name_encoded}` help prepare URLs/bodies; `{interaction_id}` and `{interaction_token}` let you reply to interactions through the Discord API. API templates exist (e.g. ready-made Roblox and ER:LC requests).

### IFTTT

- **IFTTT event type** triggers a custom event from an applet.
- **Execute an IFTTT Trigger** action fires an applet from your bot.

---

## 14. Built-in modules

Dashboard modules (configure, no blocks required). Free/Premium status in section 15.

- **Server management:** Moderation (auto-punishments), Modmail (rebuilt, free), Verification (rebuilt, free), Discord AutoMod, Auto-React, Sticky Roles, Statistic Channels, Welcomer (rebuilt), Emoji Manager, Polls Filter, Tickets (rebuilt), Invite Tracker (rebuilt, free), Honeypot (new, free).
- **Messages:** Reaction Roles (Components V2 supported), Global Chat (rebuilt, free), Polls, Media Channels, Timed Messages, Autoresponder, Sticky Messages, Embed Builder, Message Builder.
- **Community engagement:** Starboard (rebuilt), Leveling (rebuilt, free), Temp Voice Channels, Suggestions, Question Of The Day.
- **Fun:** Counting (rebuilt, free), Giveaways (rebuilt, free), Economy & Minigames, Birthdays (rebuilt, free), Music.
- **AI:** ChatGPT, Image Generation.
- **Game integrations:** Roblox Verification.
- **Utilities:** Translation, Weather.
- **Notifications:** Twitch, YouTube.
- **Dashboard tools:** Card Studio, Data Storage, Timed Events, Webhooks, IFTTT, Marketplace, Collab, Status / Status Message editor, Servers & Emojis, Errors, BotPanel, Version History.

### Notable module capabilities (from recent releases)

- **Tickets:** panels (Card / List / Embed / your own message), ticket types (private channel, thread, or forum post), up to 15 questions over 3 steps, staff tools (claim, priority, hand over, escalate, notes, saved replies, labels, move, lock, merge), automations (reminders, auto-close, support hours), 16 transcript looks, ratings 1 to 5, presets.
- **Leveling:** XP from messages, voice, reactions, forum posts, boosts, events; multipliers; double XP events; daily streaks; level curves; prestige; XP decay; weekly winners; leaderboards (all time, week, month, seasons); rank/level-up cards.
- **Invite Tracker:** fake-invite rules, leaves, rejoins, personal links, campaigns, boards, seasons, logs, per-server settings.
- **Verification:** button / code picture / questions, account checks, raid lock, rejoin handling.
- **Honeypot:** up to 5 trap channels, trap roles, softban/ban/kick/timeout/role/log, DM with secure-your-account steps.
- **Giveaways:** up to 50 winners, 1 minute to 90 days, bonus entries, entry rules, reroll, drops, claim buttons, prize codes, saved giveaways.
- **Starboard:** boards with tiers; 1 free board, up to 5 on Premium.
- **Counting:** saves, checkpoints, milestones, maths counting.
- **Birthdays:** per-member time zones, wishes, birthday book, special days.
- **Card Studio:** 100+ templates, layers (text, avatars, images, shapes, badges, bars, grids); 39 Leveling cards.
- **BotPanel (beta):** a website for your bot with leaderboards, ticket panels, inbox, ideas, ban/timeout appeals, applications, updates, status page, member profiles.

---

## 15. Free vs Premium vs Priority Hosting

From the official Premium page (informational; may be out of date).

### General

| Feature | Free | Premium |
|---|---|---|
| Bots | 1 | Unlimited |
| Servers | Up to 5 | Unlimited |
| 24/7 hosting | yes | yes |
| Beta features | no | yes |
| Collab | yes | yes |
| Status text / Status Message editor | no | yes (presence itself is free) |

### Commands & Events

| Module | Free | Premium |
|---|---|---|
| Custom Commands | up to 3 | unlimited |
| Custom Events | up to 3 | unlimited |
| Timed Events | yes | yes |
| Data Storage | 500 calls / month | unlimited |
| Webhooks, IFTTT, Transcripts | yes | yes |
| Music Actions | no | yes |
| Add commands/events in supported modules | no | yes |
| Edit commands/events in supported modules | limited | yes |

### Server management

| Module | Free | Premium |
|---|---|---|
| Discord AutoMod, Auto-React, Sticky Roles, Statistic Channels, Emoji Manager | no | yes |
| Verification, Welcomer, Polls Filter, Moderation, Tickets | yes | yes |
| Welcomer: Welcome Card | no | yes |
| Moderation: Auto-Punishments | up to 1 | up to 10 |
| Tickets: Panels / Transcripts | yes | up to 50 |
| Tickets: Connected Panels, Advanced | no | yes |

### Messages

| Module | Free | Premium |
|---|---|---|
| Reaction Roles | up to 10 menus | up to 10 menus |
| Polls, Media Channels, Sticky Messages | no | yes |
| Global Chat, Modmail (rebuilt, free since 28 Nov 2026) | yes | yes |
| Timed Messages | up to 2 slots | up to 20 |
| Autoresponder | up to 3 slots | up to 100 |
| Embed Builder | yes | yes |

### AI, games, community, fun, utilities

| Module | Free | Premium |
|---|---|---|
| ChatGPT, Image Generation | no | yes |
| Roblox Verification | no | yes |
| Starboard | 1 board | up to 5 boards (star rewards and autostar channels Premium) |
| Leveling | yes (level card, voice XP Premium) | role rewards up to 100 (free 3); XP boosters up to 100 (free 1) |
| Temp Voice Channels, Suggestions, Question Of The Day | no | yes |
| Invite Tracker | yes | yes |
| Counting, Giveaways, Economy & Minigames, Birthdays | yes | yes |
| Economy roles | up to 1 | up to 10 |
| Music | no | yes |
| Translation | no | yes |
| Weather | yes | yes |

> Several modules were rebuilt in Oct to Nov 2026 and the changelog says "every setting is free" for Giveaways, Honeypot, Birthdays, Verification, Counting, Invite Tracker and Leveling's core. The official Premium table above may lag behind those changes; check the module page or the changelog entry.

### Priority Hosting
- **Version History** (30 days, up to 20 versions per command/event).
- Card Studio keeps 100 pictures / 250 MB (Premium: 25 / 50 MB).
- Buttons and menus keep working for a year (was 30 days).

### Other plan notes from the changelog
- Premium can be bought with PayPal (1 Oct 2026) and the iOS app.
- A collaborator can buy **Single Bot** Premium for a bot they work on (needs the **Purchase Premium** permission, included in **Admin**); only that collaborator can cancel it.
- Card Studio on Premium: 80 layers, 40 pictures, 80 MB.
- Errors page history: 7 days free, 30 days Premium.
- Playbacks "watch others" is Premium.
- Free bots have a 500 per month limit on buttons; BotGhost's own module buttons don't count.
- Marketplace publishing was Premium until 17 Oct 2026, then opened to everyone.
- Free trial: nothing charged, no card required.

---

## 16. Updates / changelog

Totals reported by the changelog page at time of reading: **580 New, 137 Improved, 227 Fixed** (checked 2026-11-29). Newest first. Entries from 12 to 29 Sep come from the individual release posts because the changelog page hides older entries behind a "Show older changes" button.

### 28 Nov 2026: new Global Chat and new Modmail (two releases)
Neither adds builder blocks, events or variables.
- **Global Chat** (rebuilt, free): up to 5 networks, each linking up to 25 channels (one per server); open, join-code or owner-only access; age-restricted networks only take age-restricted channels, and standard ones never do. Rules acceptance, optional account/membership age, message rate starting at 1 per 3 seconds, link/site/word/length filters, staff channel and role per network, reports, network bans, 8 customisable messages, BotPanel support. Commands: `join`, `leave`, `rules`, `optout`, `optin`, `info`, `hide`, `unhide`, `ban`, `unban`, `banned`, `warn`, plus right-click actions.
- **Modmail** (rebuilt, free): threads as private channel (default), private thread or forum post; up to 10 staff roles (Manage Server always has access); up to 5 topics; choice of which staff messages reach the member (lines starting `#` can be kept as notes); anonymous "Staff" or custom reply name; DM mirroring with edit/delete sync for 24 hours; transcripts, log channel, account-age checks, blocking, 9 customisable messages, per-server settings, BotPanel support. Commands: `/modmail reply`, `close`, `block`, `unblock`.

### 26 Nov 2026: BotPanel applications, timeout appeals, pausing invites
- Applications on BotPanel websites (Premium with BotPanel add-on); events **When an application is sent** / **is decided**.
- Timeout appeals in BotPanel Ban appeals; `{botpanel.appeal_kind}` (ban or timeout).
- Invite Tracker can pause invites; block templates get folders.

- Builder: **Look up in a table** gains contains / doesn't contain / starts with / ends with and "whose list"; Activities permission overwrites in Create/Edit a Channel; Pause Invites or DMs can last until manually resumed; Trigger a Custom Event can skip a switched-off event; If / Else branches summarise extra checks.
- Leveling: `/xp give`, `take`, `set` accept Levels (up to a billion XP per change). Tickets: **Go to the ticket** button; staff tools can be set to Nowhere. Birthdays: repost today's announcement. Honeypot: switch for role mention pings in logs.
- Card Studio progress bars accept variables; Data Storage variables can be moved up/down within a group.
- Fixes: wrong names/pictures on cards, streak day count, "1 entries", false "does not exist" variable warnings, Welcomer module variables showing when hidden, Marketplace changelog, BotPanel display issues, Module Maker menu order.

### 18 Nov 2026: new Invite Tracker and new Leveling
- **Invite Tracker** rebuilt and free; **Leveling** rebuilt and free (see section 14).
- Builder: **Change Invite Counts**, **Invite Condition**, **Get Invite Details**, **Delete an Invite**, **When someone's invite count changes**, **Find the invite they used**, **Time Condition**, **Look up in a table**, **Add / Take away / Set to** in Run Equation, loops over voice members and members with a value.
- Variables: cooldown, date/time, `{user_voice_channel_id}`, `{user_voice_flags}`, `{voice_channel_humans[...]}`, `{user_is_booster}`, `{user_timed_out}`, `{channel_parent_id}`, `{server_afk_channel_id}`, `{leaderboard_list[...]}`.
- Card Studio: 30 new Leveling cards (39 total). Fix: boost events only running on a first boost.

### 16 Nov 2026: faster big commands
- Commands with thousands of blocks answer on first run (2,100 blocks ready in 24 ms).
- Ticket panels in threads / forum posts; **And also** checks in If / Else; **Also run on webhook messages**; `{math[...]}`, `{solve[...]}`; A to Z sort; Components V2 in Reaction Roles; five BotPanel blocks; 29 BotPanel changes; many fixes.

### 8 Nov 2026: Honeypot
- New free module. **Ban a Member** gets **Afterwards**; `{ban_banned}`, `{ban_unbanned}`; `{user_role_ids}`.

### 7 Nov 2026: new Birthdays
- Rebuilt and free. **Every member of the server** in Run a Loop; time zones in text-option Autocomplete; new date parts. BotGhost's own modules stop counting toward a free bot's limits.

### 5 Nov 2026: new Verification
- Rebuilt and free. **Pause Invites or DMs** block; **Their account** in User Condition; **From a variable** in Send a Form; `{user_account_age_days}`; `{randomCharacters(6, readable)}`.

### 2 Nov 2026: while loops and more
- **While something is true** in Run a Loop (up to 250 rounds); **Add or Edit an AutoMod Rule**; **Forward a message**; **Show typing first**; Replace same Job ID; Components V2 in saved messages; Card Studio Premium limits raised; many fixes.

### 29 Oct 2026: new Giveaways. 27 Oct: new Starboard. 26 Oct: Run now and more.
- **Trigger a Custom Event** block and **When triggered by a block** (29 Oct).
- **When the reaction count on a message changes** event (27 Oct).
- **Run now** for timed events, allowed channels for commands, number-variable cooldowns, **Matches pattern** in If / Else, Create / Delete an Emoji (including bot's own), `.each.10[...]` (26 Oct).

### 23 Oct 2026: new Counting. 21 Oct: new Tickets.
- Variable blocks much faster (Set Variable 422 ms to 0.1 ms in tests). **Format a Number**, **Send it as someone**. Ticket blocks and five ticket events.

### Mid Oct 2026
- 16 Oct: Marketplace channels, real channel/role pickers on install, Bot app emojis in emoji variables, labels on If / Else branches, attachment size variables, `{form.file.N}`, Priority Hosting buttons last a year.
- 12 Oct: **Ignore errors**; 150+ error kinds fixed.
- 11 Oct: **Marketplace** launches (packs of commands, events and variables; creator levels; community events).
- 10 Oct: **Bot Emojis** (up to 2,000 per bot, PNG/JPEG/GIF/WEBP/AVIF, 256 KB each); **Close or Reopen a Forum Post**.
- 8 Oct: **Playbacks**, rebuilt **Errors** page, **When it fails**, **Check Before It Breaks**, **Fix It For Me**, Log a Line, leaderboard pages.
- 5 Oct: emoji picker for buttons/menu options, many Message Builder fixes.
- 4 Oct: **Card Studio** and new **Welcomer** (23 paths, run-actions-later paths, Make an Image Card block).
- 1 Oct: PayPal at checkout.

### 30 Sep 2026: Collaborators can purchase Premium
- **Purchase Premium** permission; **Single Bot** plan; **Classic Lines**; phone builder settings; **Type {** in Components V2 text; fixes for premium purchase and billing.

### 29 Sep 2026: The Biggest Builder Update
- **Tree layout** (Tree/Graph, spacing, branch order), **Organize blocks**, collapse, **Groups** (`Ctrl+G`), **Find a block** (`Ctrl+Shift+F`), multi-select, right-click menu, highlight path, much faster big commands.
- **+ button**, next-step chips, blocks that auto-fill, **From a block** pickers, **Pick on the canvas**, link pills and link lines, readable result names, safer deleting.
- **Command Setup** flow, starter reply, "Nothing replies yet" warning, first-command checklist.
- **Problems** list with **Fix next**, undo/redo history, **Changed**/**New** tags, **Not connected** labels, Discard, unsaved-changes warning, many save checks.
- **Redesigned settings** on almost every block; new optional options on 30+ blocks (e.g. Purge up to 1,000 with filters, Add/Remove Roles skip, role emoji icons and colour names, audit log reasons on 8 blocks, forum posts with first message and tags, API timeout/retries/auth, music pitch/speed/equalizer).
- **Variables in fields**: type `{` for a list, wrong tags flagged, **Highlight Variables**.
- **Two new message builders** (normal and Components V2), 28 templates each, Copy/Paste JSON, **Original buttons**.
- **Go to Page** block and **Pages** on messages; `{page}`, `{page_count}`.
- **Buttons and menus**: who can press, press limits, cooldowns with **On cooldown** point, option branches on select menus, turn off after a time.
- **If / Else** conditions redone; **time checks** (Is before / Is after, Set it to a time, Add a length of time); events know what they carry.
- **Test** button on **Send an API Request**.
- **Doing things later**: Undo after a set time (16 blocks, 1 minute to 90 days), Continue later on Wait, Job IDs, **Cancel a Later Job**, `{undo_at}`, `{later_at}`, Pick a Time.
- Fixes: Error Handlers in events, cooldowns resetting on restart, big-command lag, Run the first one only, 0% chance running, Play Previous Track, Seek, `{music_loop_mode_text}`, and more.

### 23 Sep 2026: Update Roundup
- **Status Message** editor in Settings (Premium); variables in status text; **Clear the status text**.
- **Forum Channel** in Create a Channel; **Add Tags to a Forum Post** / **Remove Tags from a Forum Post**.
- **Delete their recent messages** on Ban a Member (up to 7 days).
- **What you get back** after Test Request; `{yourform.form_failed}`; `.top-percent`; **When the list is full, remove the oldest item** (rolling logs); list words work on any list variable; Discard button; enabled/disabled filters; crop avatar/banner.
- Many fixes (Ctrl+S, webhook `thread_id`, Message variables in Message commands, `{random}` re-rolling in If / Else, unique variables with braces).

### 22 Sep 2026: DM Commands
- Slash, User and Message commands can run in the bot's DMs (**Where it can be used**); `{command_context}`, `{mutual_server_id}`; **Hide from members without the required permissions**; searchable permission and role pickers.

### 21 Sep 2026: new Data Storage
- Variables read left to right (`{BGVAR_coins.leaderboard.10}`, `.top.1.member`, `.rank`, `.formatted`); **Collection of objects** (up to 1,000 items, 50 keys, find by key `[name=Potion]`); Set Variable / Run Equation / Run a Loop support for item lists; 41 ready ideas; **Comparison Condition renamed If / Else** with three guided steps; Classic Variable Formats switch.

### 17 Sep 2026: Version History (Priority Hosting)
- 30 days, up to 20 versions per command and event; preview block by block; Overwrite / Restore as new / Open in builder; **Recently Deleted**; name versions. Dashboard side menu and top bar redesign; setup turns on Privileged Intents for you; new bots go online immediately.

### 15 Sep 2026: Collab Roles and Permissions
- 18 permissions, roles Viewer / Operator / Builder / Admin, Custom, **Saved roles**, invite links (30 minutes to 7 days, 1 to 100 uses) or by Discord ID, Activity log, Ask owner, live-editing warnings. **Stop the Bot** and **Restart the Bot** blocks (`{bot_power_result}`, `{bot_power_retry_in}`).

### 14 Sep 2026: Forms V2
- 11 field types in Send a Form; extra answer variables; Hidden on every field type; Form Builder preview.

### 13 Sep 2026: Scheduled Event Blocks
- Five blocks (create, edit, start/end/cancel, delete, get) and events **starts / ends / cancelled**; `{scheduled_event.url}`, `{scheduled_event.id}`.

### 12 Sep 2026: Bot Presence and more (4 releases)
- **Bot Presence**: Online / Idle / DND / Invisible free for all bots; **Online Presence** on Change the Bot's Status (`online`, `idle`, `dnd`, `invisible`, `keep`); **Streaming** (needs Twitch/YouTube URL), **Competing**, **Custom** status types; Save as Default; Settings redesign with banner upload.
- **API Templates** (also released this day; details not read) and two further releases not identified.

---

## 17. Known gaps

- The Variables docs page (checked 2026-11-29) shows `{solve_equation[1+1]}` and its aliases; the part read gave no function list. Section 10.9 is undocumented behaviour that the account owner confirmed by probing the variable.
- The **Run Equation on Variable** block's docs list `var`, `+ - * /`, `^` (power) and brackets. That is a separate field from `{math[...]}`.

This file was built from the docs' top-level and category pages plus the 12 to 30 Sep release posts and the full 30 Sep to 26 Nov changelog. Not read in detail:

- Individual action block pages (exact option lists, e.g. every tab of Send or Edit a Message).
- Comparison/If-Else operator list; Currency and Item conditions.
- Card Studio, BotPanel, Marketplace, Collab, Status and module docs pages.
- The 12 Sep API Templates post and the two other 12 Sep releases; changelog entries before 12 Sep.
- Priority Hosting plan details and prices.
- Discrepancy to be aware of: the public Collections and Objects docs pages predate the 21 Sep Data Storage release and don't mention Collection of objects.

For anything not above, start at https://botghost.com/docs or ask in the BotGhost Discord (https://discord.gg/botghost).
