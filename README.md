# Sn1per: finds free Roblox usernames

A dark Windows desktop app. Pick a style, add a theme if you like, and press **Start**. Sn1per runs through fresh name ideas, checks each one with Roblox, and lists the free ones, best first.

## ⬇ [Download Sn1per](../../releases/latest)

> Sn1per is an independent tool. It isn't made, endorsed or supported by Roblox Corporation.

## New in 2.0

- **About 2× more free names a minute.** Sn1per now crosses off names that players already have, 100 at a time, before the one-by-one check. In a live side-by-side test (Cozy, 5–12 letters): **v2 found 143 free names a minute, v1 found 65.** Short 3–5 letter names on Fast: **86 a minute.**
- **Speed switch:** Gentle, Normal or Fast, changeable while it runs.
- **Never checks the same name twice**, even next time you open it.
- **Free / min counter**, run timer, **rarity tiers** (Legendary, Great, Good, Okay) and a **ding** on Legendary finds.
- **Export** any list to a text file or spreadsheet, plus shortcuts (F5 start/stop, Ctrl+F search, Ctrl+E export).

### 2.0 vs 1.0

| | 1.0 | 2.0 |
|---|---|---|
| **Free names a minute** (live test, Cozy, 5–12 letters, same settings) | 65 | **143** |
| Crosses off taken names 100 at a time first | No | **Yes** |
| Speed | Automatic only | **Gentle / Normal / Fast** (5 / 8 / 11 checks a second), still automatic underneath |
| Remembers names already found taken | No | **Yes**, even after closing |
| Counters | Checked, per second, taken, blocked, terminated, free | All of those, plus **free / min**, run timer and screened out |
| Rarity tiers and a ding on Legendary finds | No | **Yes** |
| Export to text file or spreadsheet | No | **Yes** |
| Shortcuts and hover tips | No | **Yes** |
| Antivirus flags on `Sn1per.exe` ([VirusTotal](#what-virustotal-shows)) | Not scanned | **2 of 69** engines (was 3 before the rebuild) |

Looking for 1.0? It's still on the [Releases](../../releases) page.

## Why Sn1per stands out

| | Sn1per | Typical username sniper |
|---|---|---|
| **Accuracy** | Asks Roblox's own sign-up check for every name, then double-checks why taken names are unusable | Often guesses from profile pages or a single lookup, so "free" names turn out taken |
| **Speed without getting blocked** | Screens 100 names per lookup, then checks the rest, staying inside Roblox's limits: about **140 free names a minute** | Either slow, or so fast Roblox blocks your whole connection |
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

> **Antivirus warning?** It's a false alarm. See [Is it safe?](#is-it-safe) below.

## Is it safe?

**Yes.** A few antivirus engines flag Sn1per because of *how it's packaged*, not because of anything it does. Here is why, and how it was checked.

### Why some antivirus programs flag it

Sn1per is written in Python and packed into a Windows program with **PyInstaller**, a popular free tool that puts Python and the app into one `.exe`. Some malware authors use PyInstaller too, so a few engines flag **every** PyInstaller program on sight. You can tell because the names are guesses, not real virus names:

| What you might see | What it really means |
|---|---|
| `Suspicious PE`, `Static AI`, `ML.Attribute.HighConfidence`, `malicious_confidence_60%` | A machine-learning guess based on the file's shape (packed, unsigned) |
| `PyInstaller` rule | "This was made with PyInstaller", which is true and harmless |
| "Windows protected your PC" (SmartScreen) | The app isn't code-signed yet and is new, so Windows hasn't seen many downloads of it |

None of these name an actual virus family. The **one-file `Sn1per.exe`** gets more of them because it unpacks itself to a temporary folder when it starts, which malware also does. The **`Sn1per.zip`** folder version doesn't, so it gets fewer flags.

### What VirusTotal shows

[VirusTotal](https://www.virustotal.com) runs a file past about 70 antivirus engines at once.

| | 1.0 | 2.0 (first upload) | 2.0 (now) |
|---|---|---|---|
| `Sn1per.exe` | Not scanned | **3 of 69**: Bkav Pro, SecureAge, Skyhigh | **[2 of 69](https://www.virustotal.com/gui/file/35e4ae256057dae3987eb5071b96cc840a2f21c4240818ab5443ada2366b2f21)**: Bkav Pro, SecureAge |
| Start-up program inside the `.exe` | Stock PyInstaller one | Stock PyInstaller one | **Built just for Sn1per** |

**Why 2.0 was flagged:** every PyInstaller app starts with the same small start-up program (the "bootloader"), malware included. Some engines flag that start-up program on sight, without looking at what the app does. On 6 December 2026 the 2.0 files were rebuilt with a start-up program compiled just for Sn1per, which the engines haven't learned to flag. **The app itself didn't change: same code, same version.**

**The 2 that are left:**

| Engine | What it says | What it really means |
|---|---|---|
| Bkav Pro | `W32.Malware.A75964DB` | The last part is a code generated from the file, not a virus name. Bkav flags a lot of harmless unsigned programs. |
| SecureAge | `Malicious` | A verdict with no virus name. It flags programs that aren't code-signed and carry extra data on the end, which is where a one-file `.exe` keeps the app. |

The other 67 engines find nothing.

### What it was tested to do

Each released `Sn1per.exe` (1.0 and the first 2.0 upload) was run in an empty test folder on Windows 11 while every connection, file and start-up change was recorded. The rebuilt 2.0 runs the same code:

| Check | Result |
|---|---|
| Internet connections | Only **Roblox** (`users.roblox.com` and `auth.roblox.com`, Roblox's own network 128.116.0.0/17, registered to Roblox) |
| Files created | Only its own files, next to the app: `sn1per-free.txt`, `sn1per-settings.json`, `sn1per-learned.json`, and in 2.0 `sn1per-checked.txt` (names already checked) |
| Start-up entries, scheduled tasks, registry Run keys | **None added** |
| Files outside its folder | **None** |
| Other programs started | **None**: only Sn1per.exe itself (PyInstaller always runs a small starter plus the app) |
| Left running after closing | **No** |

And what the code never does:

- **Never asks for or reads** your Roblox password, `.ROBLOSECURITY` cookie, tokens, browser data or saved logins.
- **Never sends anything** except the usernames it's checking, to Roblox's public sign-up check (the same one roblox.com's sign-up page uses).
- **No admin rights** needed, no installer, no background service, no auto-start, no updates downloaded.

### Check your download

Make sure your file is exactly the one released here. In PowerShell, run `Get-FileHash Sn1per.zip` (or `Sn1per.exe`) and compare with these SHA-256 fingerprints. GitHub also shows them on each release page.

| Version | File | SHA-256 |
|---|---|---|
| **2.0** | `Sn1per.zip` | `FC969943570C2F3E289AE9B81B0424B505C5B97C3540FA81A8C6B1A7FED8CABA` |
| **2.0** | `Sn1per.exe` | `35E4AE256057DAE3987EB5071B96CC840A2F21C4240818AB5443ADA2366B2F21` |
| 2.0, first upload (before 6 Dec 2026) | `Sn1per.zip` | `77B6F13FE14E9AABA38D47E1856C10F4DF3BAD221C8F3D9BBE1E3208ABEF3A71` |
| 2.0, first upload (before 6 Dec 2026) | `Sn1per.exe` | `D2E5B2F7396ADF255FD88AC96F31A961DD8D36673A74F48DFFC629E3F600B910` |
| 1.0 | `Sn1per.zip` | `38C2803F34E51B3AABDF38051F2BAF48A131EF76B1902A9757D966871C242DAC` |
| 1.0 | `Sn1per.exe` | `3DB61FBBEDE63A0B676CFE2448782D1CDA9F808F31692ADE83249CE29C289FF2` |
| both | `Roblox.Name.Finder.zip` | `F13093FCBAD956390426BD49AC6E921209DBEDFB2D42F646CB3946EBF41524D8` |

If the fingerprint doesn't match, don't run it: it isn't the official file. **Only download Sn1per from this page.**

Still unsure? Use `Sn1per.zip`, or ask your antivirus to rescan it. Most engines clear PyInstaller apps once enough people have used them.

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

Copyright (c) 2026 the Sn1per author.
