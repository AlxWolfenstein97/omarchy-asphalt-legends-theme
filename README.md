# Asphalt Legends — Omarchy theme

Remember the races? The hyprdrive? TouchDrive, even? Maybe not so much the
microtransactions. What if your desktop felt like you’re quirk-screwing and
nitro-boosting through that neon-drenched night pack — in-game violet chrome
(`#D000FF` cursor on borders / keyboard, brand `#9246FF` as main `accent`),
cyan nitro streaks, purple-black asphalt under the wheels — instead of another
flat dark mode that could belong to anyone? Hyprland’s active border runs the
same dual-accent trick as HEV, Galuga, CS, Cyber Shadow, Doom 2016, Eternal,
Caged, KI, Rising, Stanley, SF6, T2D & USFIV: **violet → cyan** at 45°.

Neon night-pack theme for [Omarchy](https://omarchy.org/). Inspired by the look
of *Asphalt Legends* — **not affiliated with Gameloft** (see
[Credits](#credits--legal-ish) below). See
[Closer than we started](#closer-than-we-started) for how the hexes were
pulled and why `accent` is not a 1:1 cursor paste.

<p align="center">
  <img src="logo.png" alt="Asphalt Legends wordmark used for README / branding" width="520" />
</p>

![Desktop preview](preview.png)

## Install

It's in Omarchy's [theme gallery](https://omarchy.org/themes/). Open the Omarchy menu, pick **Install > Style >
Theme** and paste this address:

```
https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme
```

Or paste this into a terminal:

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme.git
```

Either way the theme is switched on straight away. Don't run
`omarchy theme set` after it: a second switch skips the first wallpaper.

Coming back to it later? Pick **Asphalt Legends** in **Appearance > Theme**.

## Wallpapers

7 wallpapers come with the theme. Flip through them with
**Appearance > Background**, or `omarchy theme bg next`.

Each wallpaper starts with a short intro clip that rises out of the theme's
colors and settles on the picture, and the first one also has a slow loop.
They were made with a small scripted generator. I'm mostly blind, so they look
cool to me, but a well-sighted person might fairly call them trash. If that's
you: swap in your own, or turn intros off with
`omarchy theme bg intro disable`.

**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. It stays
completely still: no intro, no loop.

## There's more

Everything above is Omarchy's own way of applying a theme. These extras go further, and each is optional.

<details>
<summary><strong>Make the rest of the desktop match</strong> (my plugins, for every theme)</summary>

The theme already colors everything Omarchy themes. These plugins of mine
carry the same colors further, and they work with every theme, not just this
one. They're optional and don't need each other: pick what you want.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK apps: Papers, GNOME Disks, BleachBit, LibreOffice's toolbars |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)** | Websites, in Google Chrome, Chromium, Brave and Edge |
| **[OmaSteam](https://github.com/AlxWolfenstein97/omasteam)** | Steam, and with OmaWeb its store and community pages (install Steam first) |
| **[OmaChat](https://github.com/AlxWolfenstein97/omachat)** | Discord: Vesktop and other clients, and with OmaWeb the web app |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | The mouse pointer |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio (install OBS first) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud's in-game overlay (install Gaming Tools first) |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | The text console |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | The Limine boot menu (Limine machines only) |

[OmaMenu](https://github.com/AlxWolfenstein97/omamenu) isn't about colors: it makes long names in the menu
scroll so you can read them.

**All of them at once.** Leave out any line you don't want. `--yes` skips the
questions, and your password may be asked once:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine machines only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
# My way, uncomment what you want. Root GTK apps (sudo bleachbit) follow
# live too, instead of the line above (the trade is in Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh --with-root
# Open GTK4 windows repaint live: SaneAspect's gtk4-live-css, built here
# for your channel's gtk4 and rebuilt by updates (a few minutes; Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/bin/chroma-gtk4-live on
# Websites:
omarchy plugin add https://github.com/AlxWolfenstein97/omaweb.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.omaweb/install.sh --yes
# Steam: install it first from the Omarchy menu (Install > Gaming > Steam),
# then uncomment (OmaSteam's README has the rest):
# omarchy plugin add https://github.com/AlxWolfenstein97/omasteam.git --enable --yes
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.omasteam/install.sh --yes
# Discord: the web app Omarchy ships, or the client you pick in OmaChat's README:
# omarchy plugin add https://github.com/AlxWolfenstein97/omachat.git --enable --yes
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.omachat/install.sh --yes
```

**All of them gone again**, with only the packages they installed removed:

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
~/.config/omarchy/plugins/io.github.alxwolfenstein97.omaweb/uninstall.sh --yes
```

Each plugin's README covers installing and removing it on its own.

Someone else's plugin, gladly:

- **[OMCP](https://github.com/btsouth/omarchy-omcp):** an MCP desktop bridge
  that lets an AI agent switch themes, arrange windows and take screenshots,
  which is how this theme gets checked and shot.

Browse more on the [Omarchy plugin marketplace](https://plugins.omarchy.org/),
or see [just mine](https://plugins.omarchy.org/?author=AlxWolfenstein97#catalog), hearts and all.

### Why the plugins exist

Asphalt Legends landed well *inside* Omarchy’s usual theming system — which is
exactly what made me look back at how I’d done things on **Archinstall +
Hyprland + [Noctalia](https://github.com/noctalia-dev/noctalia-shell) 4.x**.
Omarchy 3.x (and even 4.x before you count the shell) only goes so far on
purpose; fair enough. After seeing a theme sit this cleanly on stock Omarchy, I
wanted to extend that system until there was no reason left for gray: some
care, traps learned the hard way, and something that could go further than the
one-palette manual rice I’d had on Noctalia — while still working across **every**
`colors.toml` theme. That also makes it more worth doing *more* themes (mine or
anyone else’s who finds these): the desktop can follow the palette farther
without each theme shipping a private stack. Build one good theme, build good
extenders, build more good themes that work as a base *and* with the
extenders — then circle back. Not an accident.

The [plugin marketplace](https://plugins.omarchy.org/) feels a bit like a game
workshop — except you’re not modding a game, you’re modding the *system*. A few
of those “just a few things” DHH talked about, until they add up. These
extenders should be on the plugins place soon if they’re not already by the time
most people see this. I figured someone else would be first to fill some of
these gaps; contributing this kind of thing is still fun, and it gave me a
reason to try themes and plugins with AI, and to learn what “they run
unsandboxed code” actually means by the time we were touching bootloader
colors — you *can* touch everything. That’s how you get thousands of plugins
in a month: AI and a powerful shell. I picked up a thing or five for whatever
Arch (or car) experiment comes next, if ever.

</details>

<details>
<summary><strong>This theme's About and screensaver art</strong></summary>

Omarchy's About screen and screensaver can show this theme's own text art. To
use it, paste:

```bash
cp ~/.config/omarchy/themes/asphalt-legends/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/asphalt-legends/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Skip this if you already have your own art in `~/.config/omarchy/branding/`,
or back it up first: that folder is really meant for *your* marks, and
there's no need to bring mine. Run the two lines again whenever you come back
to this theme. You can also change the text by hand in **Appearance >
Branding > About** (or **Screensaver**) **> Edit Text**.

The `logo.png` and `icon.png` files are the same marks as pictures, for this
page and for **Set From Image**. In my experience Omarchy's picture-to-text
step is a bit finicky with color and boxes, so the text files are the good
path.

</details>

## Taste

Anchored on in-game samples, then tuned so filled accents don’t eat labels.
If they feel loud or wrong for you, fork and retune `colors.toml` without
guilt. (Console colors live in
[OmaVT](https://github.com/AlxWolfenstein97/omavt), not this theme.)

## Good to know

- **The lock screen is Omarchy's own.** On Omarchy 4.0 to 4.5 these themes had
  their own unlock pictures. Omarchy 4.6 retired theme unlock screens: it now
  shows the Omarchy logo in your theme's colors. If an old unlock picture still
  shows up, update Omarchy itself and it goes away.

## More themes like this

[Counter-Strike](https://github.com/AlxWolfenstein97/omarchy-counter-strike-theme), [Cyber Shadow](https://github.com/AlxWolfenstein97/omarchy-cyber-shadow-theme), [Doom 2016](https://github.com/AlxWolfenstein97/omarchy-doom-2016-theme), [Doom Eternal](https://github.com/AlxWolfenstein97/omarchy-doom-eternal-theme), [C.A.G.E.D.](https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme), [HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme), [Killer Instinct](https://github.com/AlxWolfenstein97/omarchy-killer-instinct-theme), [Metal Gear Rising](https://github.com/AlxWolfenstein97/omarchy-metal-gear-rising-theme), [Operation Galuga](https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme), [The Stanley Parable: Ultra Deluxe](https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme), [Street Fighter 6](https://github.com/AlxWolfenstein97/omarchy-street-fighter-6-theme), [Terminator 2D: NO FATE](https://github.com/AlxWolfenstein97/omarchy-terminator-2d-no-fate-theme), [Ultra Street Fighter IV](https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme).

Not from a game: [Noctalia](https://github.com/AlxWolfenstein97/omarchy-noctalia-theme) brings over the
palette of the Noctalia shell, where the itch to theme everything started.

<details>
<summary><strong>How it's made</strong> (for theme reviewers and the curious)</summary>

### What's in the pack

| File | What it's for |
|------|---------------|
| `colors.toml` | The palette: the theme itself |
| `keyboard.rgb` | Keyboard backlight color |
| `backgrounds/` | Wallpapers |
| `backgrounds/intros/` | One intro clip per wallpaper, named after it (all but the wordmark) |
| `backgrounds/loops/` | The looping clip for the first wallpaper |
| `preview.png` | The picture in Omarchy's theme picker |
| `icon.txt` / `logo.txt`, `about.txt` / `screensaver.txt` | About and screensaver text art |
| `icon.png` / `logo.png` | The same marks as pictures |

The theme is files only: no scripts, hooks or anything that runs. Omarchy
generates every app's colors from `colors.toml`.

### Installing by hand

`omarchy theme install` clones the repo into
`~/.config/omarchy/themes/asphalt-legends` and switches to it. To do the same by hand:

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme.git ~/.config/omarchy/themes/asphalt-legends
omarchy theme set "Asphalt Legends"
```

Intros live in `backgrounds/intros/<wallpaper-stem>.mp4`. Omarchy 4.5 plays
them on a theme switch, and 4.6 also when you change wallpaper within the
theme. Loops in `backgrounds/loops/` are a 4.6 option.

### Closer than we started

Refine pass (2026-10): sample the live UI, then split loud outline chrome from
the main `accent` fill so selections / highlights stay readable at a glance.

1. **Cursor-literal punch** — Settings + account-linking screenshots with the
   in-game mouse cursor visible. Dominant neon pixel cluster lands on
   `#D000FF` (old brand note `#C800FE`; logo “LEGENDS” stays softer on the
   wordmark). Preview check: Omarchy/Adwaita pointer on top of the in-game
   cursor — same hue, different shape. That hex stays on `magenta`,
   `keyboard.rgb` and the first stop of the Hyprland
   dual border — outlines / LEDs, not the main filled accent slot.
2. **Main `accent`** — Pasting pure `#D000FF` into `accent` is too loud on
   every filled highlight across the desktop (menus, selections, Disks
   partitions, … — works if you squint, fails at a glance). `accent` is
   therefore brand violet `#9246FF` (post-Unite main) — same family as the
   cursor, closer than the old pink `#FF52B0`, not a literal pixel paste into
   the primary accent.
3. **UI void** — Dark purple menu backgrounds (~`#180A2C`) and header bar
   (~`#502094`) nudge `background` / `lighter_background` /
   `hyprland_inactive_border`. Shop yellow `#FFD400` updates `yellow`.
4. **Cyan nitro** — Keep electric `#40F0FF` as the second border stop (light
   trails / neon pack), not the flatter currency-token azure.
5. **Walls** — Empty Brooklyn POV wall swapped for Gameloft’s clean loading
   **key art** (`backgrounds/3-bridge-keyart.jpg`, same composition as the
   in-game loading screen, no player-ID / ratings chrome). Coastal ram stays
   as `#4`. Freecam race shots skipped — Asphalt watermarks the freecam view.

</details>

## Credits / legal-ish

- Visual inspiration and reference art from **Gameloft**’s *Asphalt* / *Asphalt
  Legends* branding and marketing. **Not affiliated with, endorsed by, or
  sponsored by Gameloft.** Just public pixels arranged into an Omarchy theme —
  no money, no official product.
- Official site wordmark ([asphaltlegends.com](https://asphaltlegends.com/))
  supplies `logo.png` / branding assets.
- Loading key art wall from the official site CDN
  (`Banner_Key_Art_Shadow` on `asphalt9.assets.gameloft.com`).
- Palette refine sampled from local in-game Settings / Gameloft Connect UI
  screenshots (cursor + chrome), not from a third-party theme pack.
- If Gameloft hates this existing, they can say so and I’ll deal with the repo
  accordingly.
- Theming extenders grew out of time on Archinstall + Hyprland +
  [Noctalia](https://github.com/noctalia-dev/noctalia-shell) (excellent engine —
  credit; its palette is an Omarchy theme now too,
  [Noctalia](https://github.com/AlxWolfenstein97/omarchy-noctalia-theme)), then
  got rebuilt as optional Omarchy plugins once 4.x made agentic molding feel
  real. Cliamp’s Omarchy-themed radio did not hurt the mood either.

## License

Do whatever you want with this theme pack unless Gameloft (or the law) says
otherwise. Fork it, recolor it, ship it in a rice. No warranty — it’s wallpaper
and hex codes.
