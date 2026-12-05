# Forever addons

Addons for World of Warcraft: Forever, fixes to a few addons by other authors, and the
Forever Addon Manager: a Windows app that puts them into the game and keeps them up to date.

Everything here is free. You need no GitHub account.

## Get started

1. Download the app:
   [ForeverAddonManager.exe](https://github.com/Vandarion/forever-addons/releases/latest/download/ForeverAddonManager.exe)
   (always the newest version, from the Releases of this page).
2. Run it. It sets itself up, finds your game and lists the addons and fixes you can switch on.

From then on the app downloads new versions by itself, only of what you use.

**If Windows warns you.** The app has no code-signing certificate, so your browser may call the
download uncommon, and Windows may say "Windows protected your PC". Choose **More info**, then
**Run anyway**, but only for a file you downloaded from this page. Smart App Control, where it is
on, blocks the app: it lets only signed apps run.

## What is here

- **Releases:** one per package. A package is a zip that holds one addon, one fix or the app.
  Only the newest version of each package is kept here; the older one is deleted when a new one
  comes out.
- **index.txt** (from the first release on): the list of packages that the app reads.
- **signing-public.pem:** the public key that the app checks every package with.

## How the app knows a file is ours

Every package and the list are signed with a key that never leaves the PC they are built on.
The app checks the signature before it uses a file, and refuses one that was changed or made by
anyone else. `signing-public.pem` is the public half of that key (key id `6686d628032144f8`).

## Fixes to other authors' addons

Some packages change an addon that someone else wrote. Such a package holds only what we
changed, under that addon's own licence: with the licence text where the licence asks for it,
and a note of what was changed. The addon itself still comes from its author.

## Not made by Blizzard

World of Warcraft is a trademark of Blizzard Entertainment. These addons and the app are not
made, checked or endorsed by Blizzard.
