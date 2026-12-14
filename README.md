# Splash-It

[![Latest release](https://img.shields.io/github/v/release/jedbjorn/splash-it)](https://github.com/jedbjorn/splash-it/releases/latest)
[![Release downloads](https://img.shields.io/github/downloads/jedbjorn/splash-it/total?label=release%20downloads&style=flat-square)](https://github.com/jedbjorn/splash-it/releases)
[![Unique cloners in the last 14 days](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjedbjorn%2Fsubfloor%2Fclone-traffic%2Funique-cloners.json&query=%24%5B%27splash-it%27%5D.unique_cloners_14d&label=unique%20cloners%20%2814d%29&color=blue&style=flat-square)](https://github.com/jedbjorn/subfloor/blob/clone-traffic/unique-cloners.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**[Project website →](https://splash-it.designs-os.com/)**

**Splash-It** is a Revit add-in by [Designs/OS](https://designs-os.com) that colors your view tabs by file. With several models and families open, you can tell at a glance which tab belongs to which, and one click puts each file's tabs back together. It is a sister app of [Gantt-It](https://github.com/jedbjorn/gantt-it).

<img width="800" height="539" alt="splash-it preview " src="https://github.com/user-attachments/assets/2d36334c-c813-4712-951e-18fb3423e2fe" />

## What it does

- **Projects** (`.rvt`) get a color fill. It is solid from the tab's left edge, then fades through the close × to half strength at the right edge, so a project's tabs join with no gap. The selected tab is at full strength with a darker line along its top. The project's other tabs are at 50 % by default, so the view you're in stands out.

  <img src="docs/images/tabs-projects.png" width="575" alt="Close-up of three blue project tabs and one orange one. The selected blue tab is the strongest, with a darker top line and a black close ×; its blue fades through the × into the next tab with no gap.">

- **Families** (`.rfa`), including one opened with **Edit Family**, get a colored L: a bar down the tab's left edge, 1 to 6 px wide, and a thin line along its top that fades out to the right.

  <img src="docs/images/tabs-families.png" width="390" alt="Close-up of three tabs: a family with a pink L, a template tab in Revit's own grey, and a family opened with Edit Family, selected, with a blue L.">

- **Templates** (`.rte`, `.rft`) keep Revit's own look.
- Every tab of a file shares its color: views, sheets and schedules alike.
- Each file you open takes the first free color in its list, and keeps it until you close it. Projects and families each have their own list of up to 12 colors. With more files open than colors, colors repeat.
- Titles and the × turn black or white, whichever reads better on the color, in Revit's light and dark themes.
- It never changes your models. It only restyles the tabs.

## Settings

Click **Splash-It** on the **Add-Ins** tab to choose your colors and how strong they are:

- Edit any color from a palette, by color code, or straight from the screen. Add, remove and reorder up to 12 colors in each list.
- Set the fill opacity and the unselected tab opacity for projects, and the bar width and bar opacity for families.
- Watch the preview change as you go. **Save** restyles your open tabs at once.
- **Export…** your colors to a file, and **Import…** someone else's, to share a look with your team.
- **Reset assignments** hands out the colors again from the start of each list.
- Untick **Color document tabs** to turn the coloring off. Your tabs go back to Revit's look.

The window follows Revit's light or dark theme.

<img src="docs/images/settings.png" width="624" alt="The Splash-It settings window: a status line reading Active, the Color document tabs tick box, twelve project color chips with fill opacity at 100 % and unselected tab opacity at 50 %, twelve family color chips with a 3 px bar width and bar opacity at 100 %, a preview of project, family and template tabs, and the Export, Import, Reset assignments, Save and Close buttons">

## Group tabs by file

Revit adds each new view tab at the end of the strip, so after a while one file's tabs are scattered among the others. Click **Group Tabs**, next to the Splash-It button on the **Add-Ins** tab, to put each file's tabs together.

Before:

![Ten tabs from three projects and two families, mixed together in the order they were opened, with a blue project's Cover Sheet View tab selected in the middle of the strip](docs/images/group-before.png)

After one click:

![The same ten tabs after Group Tabs: the blue project's three tabs first, its Cover Sheet View still selected, then the orange project's three tabs, the family with the pink L, the green project's two tabs, and the family opened with Edit Family](docs/images/group-after.png)

- The file you're working in comes first. The other files follow in the order of their leftmost tab.
- A file's tabs keep their order among themselves, and the selected view stays the same.
- Every kind of file is grouped, colored or not. A tab Splash-It can't match to an open file goes after the grouped tabs.
- With tiled or split views, each pane is grouped on its own, and no tab moves to another pane. Views in floating windows are left alone.
- It sorts once, when you click, and never on its own, so you can still drag tabs anywhere afterwards. When the tabs are already grouped, nothing happens.
- It works with the coloring on or off.

To give it a keyboard shortcut, open Revit's **View › User Interface › Keyboard Shortcuts** and search for "Group Tabs".

Group Tabs only changes the order of the tabs. It doesn't touch your model, and there is nothing to undo. If a Revit update changes the tab strip in a way Splash-It doesn't expect, it says "Splash-It can't group tabs on this Revit build" and leaves the tabs as they are.

## Loading Time
<img width="1361" height="916" alt="loadtime - splash-it" src="https://github.com/user-attachments/assets/62d99d08-0c3c-474b-8399-0e6f7a2a9870" />

## Install

<!-- Adapted from gantt-it README.md, "Install" (gantt-it commit aa83f35). -->

One setup works across supported Revit updates. Revit 2025.5 and 2026.5 and later updates use .NET 10.
Earlier updates of the same years use .NET 8. The add-in chooses the matching build each time Revit starts.
Revit 2027 uses .NET 10. For unattended installs, run `SplashIt-<version>.exe /quiet` as the user.
The MSI remains available for managed deployments.

1. Download `SplashIt-<version>.exe` from the [latest release](https://github.com/jedbjorn/splash-it/releases/latest).
2. Close Revit, then run the file.
3. Releases after v1.1.1 are digitally signed by **AnJ Arch-Tech LLC**, the company behind Designs/OS. To check, right-click the file, choose **Properties › Digital Signatures**: the signer is AnJ Arch-Tech LLC, with a timestamp. If Windows says "Windows protected your PC", choose **More info**: the publisher must read AnJ Arch-Tech LLC (v1.1.1 and older: unknown, they are unsigned), then choose **Run anyway**.
4. Accept the licence and click **Install**. The installer adds Splash-It to each Revit 2025, 2026 and 2027 it finds on your computer. It installs for you only and needs no administrator rights. If it finds none of them, it stops and says so.
5. Start Revit. If Revit asks whether to load Splash-It, choose **Always Load**.

Your tabs are now colored by file, and the **Splash-It** button on the **Add-Ins** tab opens its settings.

**Upgrade:** close Revit, then run the newer installer. It replaces the old version. If Revit asks again whether to load Splash-It on the next start, choose **Always Load** again.

**Installed another Revit year later?** Close Revit, run the installer again and choose **Repair**. It adds Splash-It to the Revit you just installed.

**Uninstall:** close Revit, then:

- Windows 11: **Settings › Apps › Installed apps**, find **Splash-It**, open its **⋯** menu and choose **Uninstall**.
- Windows 10: **Settings › Apps › Apps & features**, select **Splash-It** and choose **Uninstall**.

Uninstalling leaves two things behind: your settings in `%AppData%\SplashIt\settings.json` (your colors and choices; reinstalling picks them up again), and Splash-It's log files in `%LocalAppData%\SplashIt\logs`. To remove them as well, delete the `%AppData%\SplashIt` and `%LocalAppData%\SplashIt` folders.

**For IT:** close Revit, then run `msiexec /i SplashIt-<version>.msi /qn /norestart` in the user's own context. It installs for that user only, not when run as SYSTEM. It exits with 1603 when no Revit 2025, 2026 or 2027 is found, and can end with 3010 (restart needed) if Revit was open. To add a Revit year installed later, run `msiexec /i SplashIt-<version>.msi REINSTALL=ALL REINSTALLMODE=ecmus /qn /norestart`; installing the same MSI again does not. Details, including the exit codes for setup bundles that chain this installer, are in [docs/RELEASING.md](docs/RELEASING.md#silent-install-and-chaining).

## Compatibility

- Every update of Revit 2025, 2026 and 2027, on Windows, from each year's first release on. Older versions of Revit are not supported.
- Revit's journal file shows an "Assembly version conflict in some references" line for Splash-It (its RevitAPI and RevitAPIUI). That is expected and harmless: Splash-It is built against the year's first update, and Revit notes that it is running a newer one.
- **pyRevit:** if pyRevit's own tab coloring is running, Splash-It stays off so the two don't fight over your tabs, and its settings window says so. To use Splash-It instead, turn off pyRevit's tab coloring and restart Revit.

**Raising the minimum update (developers):** Splash-It compiles against each year's first update (`Nice3point.Revit.Api.*` 2025.0.2, 2026.0.4 and 2027.0.0), so it never calls Revit API that an older update lacks. CI fails if a Revit package is pinned higher. To use newer API on purpose, raise the version in `Directory.Packages.props` and `FLOOR` in `tools/check_revit_api_floor.py` in the same pull request, and update the first line of this section with the new minimum update.

## More projects

Other open-source projects by the same author:

- **[FAI Browser](https://fai-browser.designs-os.com/)** — lets a coding agent work in one browser tab you approve, with permission levels, secret redaction and compact page summaries. ([source](https://github.com/jedbjorn/fai-browser))
- **[Subfloor](https://subfloor.designs-os.com)** — a standing team of coding agents for your Git repository, with durable identity, memory, specs and handoffs, run through your coding harness. ([source](https://github.com/jedbjorn/subfloor))
- **[RST](https://rst-c.designs-os.com/)** — a native Revit add-in for curated ribbon profiles: admins build them, users load them with one click. ([source](https://github.com/jedbjorn/rst-c))
- **[Gantt-It](https://gantt-it.designs-os.com/)** — a Revit add-in that draws Gantt charts in your project, ready to place on sheets. ([source](https://github.com/jedbjorn/gantt-it))
- **[md-converter](https://md-converter.designs-os.com)** — a static web app that renders themed Markdown into styled, shareable HTML. ([source](https://github.com/jedbjorn/md-converter))
- **[Storybench](https://designs-os.com/storybench/)** — plan videos and slides together, then review each draft with your coding agent. ([source](https://github.com/jedbjorn/storybench-next))
- **[AnJ Cloud](https://anj-cloud.designs-os.com/)** — household file sync from a gateway you host yourself, with clients for Linux, macOS, Windows and Android. ([source](https://github.com/jedbjorn/anj-cloud))
- **[Pick-It](https://pick-it.designs-os.com/)** — a Revit add-in that picks any colour on screen, shows its RGB values on the ribbon button and adds it to Revit's custom colours. ([source](https://github.com/jedbjorn/pick-it))

## License

Splash-It is released under the [MIT License](LICENSE). Copyright (c) 2026 Designs/OS.

---

For developers: building and testing are in [docs/DEVELOPING.md](docs/DEVELOPING.md), releases in [docs/RELEASING.md](docs/RELEASING.md).
