# Sn1per: finds free Roblox usernames

A dark Windows desktop app. Pick a style, add a theme if you like, and press **Start**. Sn1per runs through fresh name ideas, checks each one with Roblox, and lists the free ones, best first.

## ⬇ [Download Sn1per](../../releases/latest)

> Sn1per is an independent tool. It isn't made, endorsed or supported by Roblox Corporation.

## Why Sn1per stands out

| | Sn1per | Typical username sniper |
|---|---|---|
| **Accuracy** | Asks Roblox's own sign-up check for every name, then double-checks why taken names are unusable | Often guesses from profile pages or a single lookup, so "free" names turn out taken |
| **Terminated vs blocked** | Tells you if a name is locked by a **terminated account** or **blocked by Roblox** | Just says "taken" |
| **Names worth having** | 9 styles with hand-picked words and shapes that fit them (SageOfDusk, BurritoEnjoyer, xShadow, MapleNook), themes, and *More like this* | Random letters or word + numbers |
| **Short names** | 3–5 letter searches use number/underscore shapes that can still be free (Ko7ra, Zed_7) | Return nothing, or hammer Roblox with impossible names |
| **Gets smarter** | Learns which styles, shapes and lengths turn up free, and remembers between sessions | Same blind guessing every time |
| **Safe for your account** | **Never asks for your password, cookie or token.** No proxies; automatic speed limits keep your connection from being blocked by Roblox | Many ask for your `.ROBLOSECURITY` cookie, a common way accounts get stolen, or flood Roblox and get you blocked |
| **Easy** | A double-click Windows app with a dark UI, live counters, search, shortlist and right-click menus. Everything is saved on your PC | Command-line scripts or sketchy web pages |

## Download and run

From the **[Releases](../../releases/latest)** page, download one of these:

- **`Sn1per.zip` (recommended):** unzip it, open the `Sn1per` folder and run `Sn1per.exe`. Keep the folder together.
- **`Sn1per.exe`:** a single file. Easier to move around, but more antivirus programs flag it.
- **`Roblox.Name.Finder.zip`:** the earlier, faster finder for short, rare-looking names.

Nothing to install and no account needed. Windows 10 or 11.

The first time, Windows may say *"Windows protected your PC"* because the app isn't code-signed. Click **More info → Run anyway**.

> **Antivirus warnings:** the app is packed with PyInstaller, which bundles Python and the app into one program. Some malware is packed the same way, so a few antivirus engines flag *every* PyInstaller app on sight, with names like "Suspicious PE", "malicious_confidence_60%" or "Static AI". These are guesses about how the file is packed, not detections of harmful code. The zipped folder version gets fewer of them. Sn1per only asks Roblox whether usernames are free and saves text files next to itself.

## What it does

- **9 styles:** cute, funny, fantasy, sci-fi, competitive, cozy, minimalist, normal, random. There's an optional theme ("ocean", "space cats"), plus options for length, capital letters, numbers, underscores, and "stop after N free".

  | Style | Examples |
  |---|---|
  | Cute | HoneyCupcake, LilHoneybee, MomoPanda, Tulipkins |
  | Funny | BurritoEnjoyer, ProfessorSpoon, KazooHoarder, BagelShmagel |
  | Fantasy | SageOfDusk, ObsidianDragon, Thalian, LadyLyrwyn, Ravensong |
  | Sci-fi | NovaPrime, AgentBeacon, HoloHelix, Korion, Orbitron |
  | Competitive | xShadow, ItsTitan, CobraGG, PhantomTV, ViciousViper |
  | Cozy | MapleNook, ToastyTeapot, DrowsyCabin, Foxhollow |
  | Minimalist | AshVale, RueStone, Lora, Zeno |
  | Normal | Kai47, Zed_7, Ko7ra, Jx9, ItsKai, Fox88 |

- **Short names (3–5 letters):** names that short are almost all taken unless they have numbers or an underscore, so short searches use those shapes. In testing, the free ones were mostly 5 characters (like `Xa3zq`, `Ko7ra`).
- **Learns while it runs** which shapes and lengths turn up free, and saves it for next time. The best names go to the top, ranked by a rarity score.
- **Live counters:** checked, per second, taken, blocked, terminated, free.
- **Tabs:**
  - **Free names:** copy, ♥ save to shortlist, *More like this*, recheck all, open the file.
  - **Can't be used:** each name says **Terminated account** (a banned account holds it forever) or **Blocked by Roblox** (filtered, breaks the rules, or held by Roblox).
  - **♥ Shortlist:** check all, copy, remove.
- **Check your own names:** type up to 25 and press Check.
- **Search box** and **right-click menus** on every list.
- **Safe suggestions:** offensive words and names pretending to be Roblox staff are filtered out.

## Use it responsibly

"Free" means free *when checked*: someone can claim it first, and Roblox makes the final call. Sn1per keeps to safe speeds on its own. Don't run several copies at once or use proxies to get around Roblox's limits; that's against Roblox's rules and can get your connection blocked from Roblox for a while.

## License

**All rights reserved.** You may download and use Sn1per for personal use. The source code is not public, and copying, redistributing, modifying or reverse engineering the app is not allowed. See [LICENSE](LICENSE).
