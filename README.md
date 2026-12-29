# Wardrobe

A little project for FFXIV, built with help from [Lumo](https://lumo.proton.me) (Proton's AI
assistant). Wardrobe is the desktop companion for your FFXIV modding setup: it talks to
[Penumbra](https://github.com/xivdev/Penumbra) through the **WardrobeBridge** Dalamud plugin, so
the mods you see here are the mods in your game. Toggle one and it happens right now. No
alt-tabbing, no "did I reload?", no guessing which folder that outfit mod ended up in.

Join the [Discord](https://discord.gg/invite/9GaGThEk7G)!

> **Key required for access to Wardrobe.** You can request one in the Discord!~ :D
>
> **Requires the accompanying WardrobeBridge plugin** to use the app.
> 
> https://raw.githubusercontent.com/juush/wardrobe-bridge/main/repo.json

## What works right now

### Download and manage mods

ADHD? No problem! Everything you need is shiny, new, and all in one place:

- **All-in-one hub:** handle downloads, preview images, and conflicting mods without leaving the
  app.
- **Zero tab clutter:** stop juggling four different browser tabs just to find and grab files.
- **Hassle-free installs:** no more digging through your Downloads folder to find a mod.
- **Stay up to date:** never second-guess whether you missed an update again. :)

The details:

- **Live mod list** straight from the game: enabled state, folders, priority, version, author and
  description, with search, sorting, and **Enabled** / **Update** filters.
- **One-click toggle** for any mod. It writes through Penumbra, so the game updates instantly.
- **Conflict warnings** before you break something: enabling a mod that edits the same game files
  as another enabled mod tells you which mods collide and what they share.
- **Folders you can actually use**: create, rename, move and delete Penumbra folders, drag mods
  between them, select several at once.
- **Mod detail**: preview image, notes, and all of the mod's option groups (Single / Multi / IMC /
  Combining) editable right from Wardrobe.
- **Duplicate detection**: find the mods that install the same files before they fight.
- **Backups**: zip up your Penumbra config (mod list and settings) or archive the whole mod
  folder. Restoring keeps a safety copy of your current state first.
- **Mod updates**: checks your mods against XIV Mod Archive versions, then downloads and
  installs the new archive over the old folder. `.zip` and `.7z` both work, and the previous
  version is kept as a backup.
- **Collections**: pick which Penumbra collection Wardrobe acts on.
- **Glamourer peek**: a read-only look at your current character's appearance.
- **Install straight from Multiple Marketplaces**: open a marketplace page inside Wardrobe and install the mod
  without ever leaving the app.

### Profiles and the social side

- **Your profile**: avatar, display name, bio, tags.
- **Stores**: creators get a name, a description and a feed of posts. Posts with an image are
  **AetherLens** posts; text-only posts are **Kupo!** posts.
- **Your Feed** (the home page): a two-column feed of AetherLens and Kupo! posts from the stores and people
  you follow, plus the founder's posts always (needed for testing to get urgent messages
  out! will change at 1.0).
- **Follow / unfollow** stores and people, check your subscriptions, search for profiles.
- **Tester uploads**: testers can upload avatars and post images (up to 15 MB). Tester access
  comes from redeeming a tester key or from an admin flagging your account.

### Everything else

- **Radio player**: a built-in radio for when you are modding.
- **Updater with channels**: pick stable or testing, get an in-app prompt with release notes,
  download and install from inside the app. There is a full changelog page too.
- **Settings**: bridge port, Penumbra config folder, update channel, Discord link, logs.
- **Logs**: the app log and the bridge's log in one place, so a bug report is actually useful.

### The in-game tablet

WardrobeBridge also draws a little tablet inside the game. Toggle it with `/wr` or `/wardrobe`,
minimise it to a pill, drag it around by its bezel. On it:

- **Penumbra**: browse your folders in Miller columns; click a mod and its settings slide down
  from under the tablet.
- **AetherLens**: an Instagram-style feed of image posts, post detail with the image on the left
  and comments on the right, and a comment box that posts to Wardrobe through the desktop app.
- **Settings**: pick a wallpaper for the tablet, see app info.

The tablet has a Pixel-style status bar with a clock, messages and mod-update chips, and the app
pushes your update count to it so you can see what is waiting from inside the game.

## Work in progress

**Wardrobe Marketplace**
If the app gains traction... I've got big plans here, including tag-based auto sorting of your
downloads into folders of your choosing. No more messy mod lists.

**Mod Presets**
Sick of turning mods on and off because of conflicts? Wardrobe has your back. Working on mod
group presets so you can switch looks, vibes, and OCs in one click.

Also in the pipeline:

- **Messages**: the tablet's messages chip is ready and waiting for the inbox to be built in the
  app, then the two will talk.
- **More tablet apps**: folders and collections screens, an install browser and a fuller settings
  page are all on the list. The tablet should eventually feel like the desktop app's little
  sibling, not just its feed.
- **Upgrade to DT**: the "Upgrade to DT" item in the mods page More menu is disabled with a
  "Soon" badge. It will upgrade a single `.mtrl` or `.tex` file to Dawntrail format. The format
  notes are written down; it needs real Endwalker-era samples to test against.
- **A real stable channel**: right now new builds go out as testing (alpha) releases, and stable
  gets promoted by hand once they have been tried.
- **Thumbnails in the tablet**: mod images in the in-game mod list are letter tiles right now;
  real thumbnails are the next step.

## Known limitations and potential bugs

Nothing here is hidden. If you bump into one of these, that is us, not you.

- **The tablet needs the desktop app for some things.** AetherLens posts and comments are pushed
  from Wardrobe over the local bridge. Close the app and the tablet's feed stops updating, though
  the last posts it received stay on screen.
- **Images in published builds**: posts and profile pictures load from Supabase Storage. If you
  are on an older build where they show up broken, it is the production CSP blocking the storage
  host. It is fixed in 0.2.4-alpha.1 and later.
- **The update filter** only knows about mods whose update check has run and whose update map key
  matches the mod's folder or name. If a mod with an update is not showing up, that is the first
  thing to check.
- **Restoring a Penumbra backup** rewrites the config folder, but newly created empty folders in
  Penumbra's virtual file system can need a Penumbra reload or restart before Penumbra shows them.
- **Tester features need a tester flag.** Uploads are gated behind `profiles.tester`. If the
  image picker is missing, your account is not flagged yet.
- **Username uniqueness is checked in the database.** If your database has not had the
  `0017_editable_username` migration applied, changing your username will fail with a database
  error rather than showing the nice message.
- **The updater is only as good as `latest.json`.** The stable channel currently points at the
  last stable release, and the testing channel at the latest alpha. If an update check says no
  platform was found, check that the latest release actually has a Linux asset (the Linux job had
  a rough patch in the alpha series).

## Getting Wardrobe

Releases are published on GitHub:

- **Testing (alphas)**: [juush/wardrobe-testing-releases](https://github.com/juush/wardrobe-testing-releases)

Download the installer for your platform (Windows NSIS installer or Linux AppImage) and run it.
The app checks for updates on the channel you pick in Settings.

You also want **WardrobeBridge** in Dalamud for the in-game side (mod toggling, folders, the
tablet). The app works without it for
the social features, but the mod list needs it.

## Credits

- [Penumbra](https://github.com/xivdev/Penumbra) for the mod system this is built on.
- [Dalamud](https://github.com/goatcorp/Dalamud) for the plugin platform and the tablet's home
  in-game.
- Everyone who tests the alphas and reports what broke.
- Love you. :) Thank you for reading.
