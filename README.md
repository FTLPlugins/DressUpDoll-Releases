![DollHouse](cover.png)

# DollHouse

**Dalamud repo link** (paste into `/xlsettings` > Experimental > Custom Plugin Repositories, full steps in [Install](#install)):

```
https://raw.githubusercontent.com/FTLPlugins/DressUpDoll-Releases/main/repo.json
```

🛠 Support Discord: https://discord.gg/4z4yqDpufM

**DollHouse (formerly DressUp-Doll) is your central place to dress up yourself and your synced partners, with a Play Room full of games to enjoy together.**

👗 **Dress up yourself:** select yourself and build your look in one window. Mix gear, dyes, Glamourer designs and Penumbra mods, set your Moodles, title, emotes and poses, then save the outfit for later. See which mods your partner has enabled and their priority. If another mod is overriding your selected one, a single click puts yours on top, only for that outfit.

🎮 **Dress up your synced partners:** Pair with a Partner, Dress each other up, Take Control and become their Doll. Design outfits from their own Penumbra mods and Glamourer designs or make your own, with a live preview while you work. Control their Emotes and get them into the pose you desire, adjust their Heels setting and lock them in place if you wish. Want a new look yourself? Send a Request to be Dressed.

<p align="center"><img src="screenshots/outfits.png" alt="Outfit designer: gear and dyes slot by slot" width="480"></p>

<sub>Most pictures on this page are drawn previews of the plugin's pages, with made-up names.</sub>

💇 **Full looks, not just gear (New):** outfits can now include hairstyle, hair color, highlights, eye color, lipstick and height, and can show or hide the hat and weapon. Partners can't change your body appearance until you turn it on. Recolor the materials on each piece of equipment with any color you like.

🤺 **Remote Live Pose Access:** The DollPose system is a remote LivePose translation system to allow you to control your partner's LivePose from your side. Freeze both animations while you pose, and right-click a dot to mirror or copy it to the other side. This includes sending full .pose or .livepose files to position your partner. Up to 4 synced partners for group posing.

<p align="center"><img src="screenshots/body.png" alt="Doll Control: emotes, cpose, Simple Heels and DollPose" width="480"></p>

🔃 **Reaction Triggers:** Create Triggers based on chat, emotes (at you or near you), and the Color Game where you can link triggers to the different colors.

🧩 **Integrated with other Popular Plugins:** Share granular access to your own or let them create them for you.
- Moodles (Easy to Use Formatting UI with a Symbols picker, Use for your own as well)
- Honorific (Easy to Use Formatting UI with a Symbols picker, Use for your own as well)
- Character Select+
- Customize+

<p align="center"><img src="screenshots/moodles.png" alt="Writing a Moodle with colour, glow and italics, and its preview" width="480"></p>

<p align="center"><img src="screenshots/picker.png" alt="Moodle icon picker with search and a big preview on hover" width="480"></p>

🗃 **Transfer Mods Directly:** pick a PMP or one of your installed Penumbra mods. Once they accept, it installs into their Penumbra already set up with your settings.

🎲 **The Play Room:** Games to play with your synced partners. Set the rules and penalties before you start.
- **Dice Duel:** has its own window. The lower roll takes a penalty, and the winner can pick it.
- **Simon Says:** do the emote in time, but only if Simon said so.
- **Hide and Seek:** follow the hot and cold bar to find your partner. Up to 7 can seek at once.
- **Color Heart Game:** fill up hearts from the colors people say in chat and the /dotes you get. Play it together or on your own.
- **DungeonRun:** a fun way to do your Daily Roulettes, where Damage and Chests take their toll on your armor or offer a bit of relief.

<p align="center"><img src="screenshots/games.png" alt="Dice Duel rules and penalties" width="480"></p>

🔏 **Safety first:** every permission starts **Off** for a new partner, plus a Safety switch, an inactivity lock, and release and stop commands. Your synced partners have to grant access to you, from each module clear down to the folders you can access and even the Mod, Moodle or Honorific itself. Each Module also comes with a number of permission settings, and you can limit partners to the same zone.

<p align="center"><img src="screenshots/pairs.png" alt="Pairs page: what one partner is allowed to do" width="480"></p>

📖 **Easy to get into:** a built-in Guide (the ? button) with step by step instructions, a small bar to fold the window into, and a Community chat for verified players.

***Adult Features (18+, optional, Disabled by default)***

💓 **Lovense:** connect your toys and let a trusted partner control them, or link them to your fights with VibeRun and combat triggers. Reaction Triggers can play a toy pattern too. Using both the new Game Mode and Cloud connect options it maintains a reliable connection. Use the Desktop App or Mobile Apps. Intiface isn't needed.

⚔ **Combat Controlled Vibes:** Pre-designed for each class or type of vibration, or create your own. Balanced for each Class Type. Receive your partner's actions as well based on their class type if you enable them to affect your toy in permissions.

📋 **Obedience App:** earn Daily Points from duties and games and send them to your Obedience tasks, on your own or with a partner who approves them. (Separate ObedienceApp.com account required)

**Requires:** Glamourer and Penumbra.<br>
**Optional:** Customize+, Character Select+, Moodles, Honorific, Simple Heels, LivePose.

## Who can change you

- **Per partner:** each pair has its own permissions, grouped by Outfits, Emotes, Moodles, titles and the rest. For each one you choose off, "ask me first", or "go right ahead".
- **Where:** limit a partner to the same zone, to your party, or anywhere.
- **Timeout lock:** step away and you lock. Outfits and emotes wait for you to say yes, the rest is turned away until you're back. You set how long it waits (1 to 120 minutes, 15 by default), whether only the game counts as being active, and whether coming back unlocks it.
- **Safety switch:** one click (or `/doll safe`) takes everything off, stops every partner action and keeps you online.

## Install

1. In game, open Dalamud Settings (`/xlsettings`) and go to **Experimental**.
2. Under **Custom Plugin Repositories**, paste this link, tick the box next to it and click **Save**:

   ```
   https://raw.githubusercontent.com/FTLPlugins/DressUpDoll-Releases/main/repo.json
   ```

3. Open the plugin installer (`/xlplugins`), search for **DollHouse** and install it.

Type `/doll` to open the main window.

**Testing builds:** to get new features early, turn on plugin testing builds in Dalamud Settings > Experimental, then right-click it in the plugin installer and choose **Receive plugin testing versions**.

## Commands

| Command | What it does |
| --- | --- |
| `/doll` | Opens the main window |
| `/doll safe` | Turns the Safety switch on or off |
| `/doll release` | Takes off anything a partner put on you |
| `/doll stop` | Stops emotes, games and toys right now |

## Help and community

Questions, bug reports and ideas: join the [DollHouse Discord](https://discord.gg/4z4yqDpufM).

## What private/Lovense data is held on the server?

*The server does not keep any lists of mods or character data, it's all live request based.*

- **Database** (until the account is deleted): Doll UID, character name, home world, and a hash of your ContentID (CharacterID for XIV), never the ContentID itself, plus a hash of your Doll key. It also holds optional Lodestone verification, your pairs, on/off permissions and blocks. Obedience links are stored with the secret encrypted.
- **Per-user live state**: your zone and your partners' zones, which are never shared, so partners only see "same zone". XIV shows you more than this does.
- **Mod files**: a mod is only uploaded after your partner accepts it. It waits on the server until they download it, is deleted as soon as they do, and anything left over is deleted after 24 hours. There is ***no*** ability to give others the ability to transfer files without confirmation and there never will be, please don't ask.
- **Lovense** has multiple integrations to help those who have router issues, and is meant to use the latest connectivity from Lovense without Intiface.
  - **Cloud** option commands go through the server (and Lovense's own cloud), however we hold no data. Your toy list is kept on your own PC, not on the server, so you only scan the QR code again if you unlink or switch accounts.
  - **Game Mode**: all data is sent locally through your computer only to your phone app and never touches or connects to the server.
- **Community chat**: keeps the last 500 messages and wipes the rest. Only Verified users will see and have access to community chat.
- **Verification**: highly recommended so that another person who shares your name on another world can't technically impersonate you. Without Lodestone verification the plugin matches you by ContentID and character name as multiple layers, but someone else ***can*** technically use another mod to impersonate you if they have both pieces of information. Verification stops this.

*XIVAuth will be considered, but that requires the code open and I am not certain I want it there just yet. Your security is my top priority.*

## About AI

Development AI was used in the production of this plugin. FTLabs supports the use of Development AI as a tool to accomplish logical development as well as General Daily use of AI as an assistant. This plugin was developed to bridge many gaps in fun and play between synced partners, and that's exactly what we did.

FTLabs does not support the use of AI in any form of creative content such as art, music and other avenues in any form of commercial use. You simply cannot replace a human, nor should we. This plugin, however, is free to use and always will be.

So please! ...if anyone feels like making the art for the plugin, we would love to have some, and you'll be credited.
