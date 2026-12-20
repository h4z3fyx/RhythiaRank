# Rhythia Rank

[**Download Rhythia Rank for Windows (.exe)**](https://github.com/h4z3fyx/RhythiaRank-Releases/releases/latest/download/RhythiaRank.exe) · [Release notes and SHA-256](https://github.com/h4z3fyx/RhythiaRank-Releases/releases/latest)

**How high could you climb in 30 minutes? How fast could you reach the top 1,000?**

Rhythia Rank turns an offline profile into a personal speedrun. Start the timer, play your maps, then save your time, RP gained and estimated global rank. Try again and see if you can beat your last run.

If you’re banned from online play and still enjoy playing offline, you can also see where your RP would put you on the global and country leaderboards. Your scores stay on your PC. The app doesn’t submit scores, change your ban or give you an official rank.

**Rhythia Rank is an independent project. We are not affiliated with, endorsed by, or sponsored by Capo Games.**

## In-game preview

| Map select · top left | After a map · top right |
| :--- | :--- |
| <img src="map-select.png" width="475" alt="Demo profile with 17,329 RP, global rank 29 and Polish rank 3"> | <img src="score-submitted.png" width="376" alt="Score submitted. 12 RP gained, 17,329 total, up two places to global rank 29"> |
| Compare your offline RP with the global and country leaderboards. | See RP gained and your new total as soon as the game saves the score. |

These previews use sample data. When the global rank arrives, the popup gives you the full display time to read it. You can also check **Last map** in the app.

## Getting started

1. Download the unsigned executable and run it on 64-bit Windows 10 or 11 with .NET Framework 4.8. No installer is needed.
2. Select an offline profile in Rhythia and play in Lock mode. Use a borderless or windowed display.
3. Choose a country and a map filter. Use **Test popup** and switch back to the game to preview the result.
4. Click **Done** to keep the overlay running. Double-click the tray icon to reopen settings or right-click it to exit.

![Settings with sample data](settings.png)

The overlay hides on Alt+Tab. Ranks are estimates based on active players. Ties share a position. The map filter only affects notifications. The game controls your actual RP. Autoplay and replay filtering depends on the markers in saved scores. Custom skins can affect menu detection.

## Your first speedrun

1. Select an offline profile in Lock mode. For a fair comparison, start each attempt with the same RP.
2. In Rhythia Rank, choose **Speedrun → Start**. The clock keeps running through menus and Alt+Tab. Use **Pause** and **Resume** if you need a break.
3. When you reach your target, click **Finish**. Choose **Save run** to keep the result or **Discard** to skip it.
4. Open **Recent runs** on the Speedrun screen to compare times, estimated global positions and RP gains. Use **Delete** to remove a saved run.

![Speedrun history with sample results](speedrun.png)

The timer is manual. RP gained is the difference between the offline profile’s totals at Start and Finish. Use the same profile throughout. The ranked-only filter affects popups, so unranked plays can still affect your run if the game awards RP. A dash means a value was unavailable.

## Files

| File | Purpose |
| --- | --- |
| [RhythiaRank.exe](https://github.com/h4z3fyx/RhythiaRank-Releases/releases/latest/download/RhythiaRank.exe) | Run the Windows overlay. No installer required. |
| [SHA256SUMS.txt](SHA256SUMS.txt) | Compare this checksum with the downloaded executable. |
| [speedrun.png](speedrun.png) | Example run times, estimated ranks and RP gains. |
| [map-select.png](map-select.png) | Global and country rank preview. |
| [score-submitted.png](score-submitted.png) | RP gain, total and rank change after a map. |
| [settings.png](settings.png) | Preview the settings before downloading. |
| [LICENSE](LICENSE) | License for the application. |
| [OFL.txt](OFL.txt) | License for the embedded Nunito typeface. |
| [README.md](README.md) | Download instructions, usage and privacy notes. |

## Privacy

Saved attempts stay in `%LOCALAPPDATA%\RhythiaRank\runs.json`. Earlier versions stored times in `runs.txt`. A screenshot of your history can reveal when you played.

The app reads the local Rhythia profile and scores without editing them. It checks a small strip of the game window in memory to recognize map selection. It requests leaderboard pages from Rhythia, including the selected country code for regional comparisons. Your player name, scores and screen images stay on your PC.

Automatic country selection uses the Windows region. **Detect** optionally checks your IP country with Cloudflare after confirmation. A VPN may change the result.

The app is distributed through GitHub Releases. GitHub automatically generates archives of the public repository. Download the EXE under Assets. [Software license](LICENSE) · [Nunito font license](OFL.txt)

