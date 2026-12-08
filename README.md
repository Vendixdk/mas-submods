# VendixDilan Submods

A pack of submods for [Monika After Story](https://github.com/Monika-After-Story/MonikaModDev): new things to talk about, things to do together, games, reactions and a few quality-of-life settings. It comes with its own updater, so after installing once you get new versions from inside the game.

> **Heads-up:** *Rest and Moods* has suggestive, adult-themed content (an aroused mood and related dialogue). If that's not for you, delete the `RestAndMoods` folder after installing; everything else works without it.

## Requirements

- Doki Doki Literature Club with **Monika After Story 0.12.20** installed
- Windows (*Start with Windows* and *Borderless Window* are Windows-only; the rest should work anywhere MAS does, but it's only tested on Windows)

## Installing

1. Download `mas-submods-<version>.zip` from the newest release under [Releases](../../releases).
2. Close Monika After Story.
3. Right-click the zip > **Extract All...** > **Browse**, pick your DDLC folder (the one with `DDLC.exe` in it), and click **Extract**. If Windows asks about files with the same name, choose **Replace**.
4. Start the game. **Settings > Submods** should now list *VendixDilan Submods* and *Submod Updater*.

If nothing shows up, check that the files ended up in `DDLC\game\Submods\` and not in `DDLC\game\game\Submods\` or in a folder named after the zip.

## Updating

You only need the zip once.

- When MAS starts, the Submod Updater checks this repository for a new release (at most every 6 hours) and shows a small notification if there is one.
- Go to **Settings > Submods > Submod Updater** and click **Update**. **What's new** shows the release notes.
- Close MAS (say goodbye) and open it again to use the update.
- If an update causes trouble, **Undo last update** puts the previous files back.

Nothing is downloaded until you click Update. Every file an update replaces or removes is copied to a `submod-updates` folder next to `DDLC.exe` first, which is what Undo uses. Untick *Check by itself when MAS starts* if you'd rather only check by hand.

## What's in it

| Submod | What it does |
|---|---|
| **Ask Monika** | Personal questions for Monika under *Talk > Hey, Monika...*: what she looks like, her last name, her type, her perfect day and more, plus a round of quick questions. After you've told her about your looks, she gets curious and asks if she can learn a bit more about you too. |
| **New Topics** | Fifteen new conversations Monika can bring up: manners, fireworks, your pets, time, rules, eco tech, families, distance and more. |
| **More Talk** | New *I'll be right back* reasons, new moods, new goodbyes with their own welcome backs, new compliments, and more answers to *I love you*. |
| **Headpats** | A headpat mode in the Extras menu, plus a few other touches. Open Extras, press Start under Headpat, then click or rub Monika's head. Enter stops. |
| **Minigames** | Rock-Paper-Scissors, Tic-Tac-Toe, Four in a Row, Blackjack and 31 in the Play menu. |
| **Calendar Reminders** | Ask Monika to remind you of something. She writes it on the calendar and brings it up when the day comes. |
| **Game Reactions** | Monika reacts when you play Fortnite, Minecraft, VRChat or Roblox, and those games' topics join her random topics. Needs *Window Detect* in Settings (notifications also need Alerts on). |
| **Site Reactions** | Monika reacts to Character.AI (and the club members on it) and to AI chat sites, and talks about AI. Needs *Window Detect* in Settings. |
| **Rest and Moods** | An aroused mood and a way to step away for a bit (adult-themed), plus: she sends you to bed if you keep saying you're tired, notices when you come back from sleep too soon, and greets you differently late at night. |
| **Gift Skip** | Monika unwraps a big pile of sprite-pack gifts all at once instead of reacting to each one. |
| **Wardrobe Access** | Change Monika's clothes at Normal affection instead of Happy, and she keeps them on. |
| **Save Backups** | Backs up Monika's save every so often into a folder you choose, and lets you make a backup whenever you want. |
| **Start with Windows** | Monika can start up by herself when your computer does, with her own greetings for it. |
| **Borderless Window** | Adds *Borderless* to *Settings > Display*: fills the screen like fullscreen, but doesn't minimize when you click somewhere else. |
| **Dawn and Dusk** | Choose how long the orange light of dawn and dusk lasts. |
| **Submod Updater** | Updates this pack from inside the game (see above). It can update other submods too. |

Each submod has its own entry (and most have settings) under **Settings > Submods**.

## Using the Submod Updater for other submods

The updater isn't tied to this pack:

- Submods made for the *Submod Updater Plugin* show up in it automatically.
- Any other submod that publishes GitHub releases can be added in `game/Submods/SubmodUpdater/sources.json`. See `sources.example.json` next to it. Updates of this pack never touch `sources.json`.

It refuses downloads that would break MAS: a second copy of a submod that's already installed, files that would replace MAS's own files, or paths that point outside the game folder.

## Privacy

The updater only talks to GitHub (`api.github.com` and GitHub's download servers) to look for and download releases. It doesn't send anything about you or your game. *Game Reactions* and *Site Reactions* use MAS's own Window Detect, which stays on your computer.

## Uninstalling

Close MAS. If you use *Start with Windows*, turn it off in its settings first. Then delete these folders from `game\Submods\`:

`AskMonika`, `Autostart`, `BorderlessWindow`, `DawnDusk`, `GameReactions`, `GiftSkip`, `Headpats`, `Minigames`, `MoreTalk`, `NewTopics`, `Reminders`, `RestAndMoods`, `SaveBackups`, `SiteReactions`, `SubmodUpdater`, `VendixDilanSubmods`, `WardrobeAccess`

and, if you like, the `submod-updates` folder next to `DDLC.exe`.

## Credits

Made by VendixDilan. The Submod Updater ships Mozilla's CA certificate list (`cacert.pem`, from [certifi](https://github.com/certifi/python-certifi), MPL-2.0) so MAS can talk to GitHub securely.

Not affiliated with Team Salvato or the Monika After Story team.
