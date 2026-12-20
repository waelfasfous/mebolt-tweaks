# Mebolt Tweaks

A Windows 10 and 11 app that tunes a PC for gaming. It has 321 tweaks, each one explained before you apply it, and each one can be undone.

[Download and details at mebolt.com](https://mebolt.com)

![Mebolt Tweaks dashboard](images/dashboard.jpg)

## What it does

- Applies tweaks for CPU, graphics, memory, storage, network, input and power.
- Finds games from Steam, Epic, GOG, Ubisoft, Riot, Battle.net and EA, and applies a boost only while a game is running.
- Keeps the old value of everything it changes, so you can undo one tweak or all of them.
- Finds settings left behind by other "optimizer" tools and puts the Windows default back.

## How it is built

| Part | Stack |
| --- | --- |
| Interface | React 19, TypeScript, Vite |
| Desktop app | .NET 10, WinForms window with WebView2 |
| Engine | C#: registry, services, power plans, Task Scheduler, NVIDIA driver profiles |
| Accounts | Supabase |
| Website | React on Cloudflare |

## Things I had to get right

**Undo comes first.** A tweak that cannot be put back does not go in the app. Changes are tested in Windows Sandbox before a release.

**Anti-cheat.** Turning off Memory Integrity can stop games that use Riot Vanguard or FACEIT. If one of them is installed, the app refuses until you confirm that change separately.

**The shutdown error.** If you shut down Windows during a game boost, an `sc.exe 0xc0000142` error box appeared. Mebolt was trying to restart services while Windows no longer lets programs start. It now detects the shutdown and leaves that step to the next boot.

## Status

Released and updated often. It is a commercial product with a free plan, so the source is private.
