# Rhythia Rank 1.3.0

[**Download Rhythia Rank for Windows (.exe)**](https://github.com/h4z3fyx/RhythiaRank/releases/latest/download/RhythiaRank.exe) · [Release notes](https://github.com/h4z3fyx/RhythiaRank/releases/latest)

**How high could you climb in 30 minutes? How fast could you reach the top 1,000?**

Rhythia Rank turns an offline profile into a personal speedrun. Start the timer, play your maps, then save your time, RP gained and estimated global rank. Try again and see if you can beat your last run.

If you’re banned from online play and still enjoy playing offline, you can also see where your RP would put you on the global and country leaderboards. Your offline runs stay local. Optional community challenges share your chosen nickname and RP gain with other players. The app never submits scores to Rhythia, changes your ban or gives you an official rank.

**Rhythia Rank is an independent project. We are not affiliated with, endorsed by, or sponsored by Capo Games.**

## In-game preview

| Map select · top left | After a map · top right |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/h4z3fyx/RhythiaRank/assets/map-select.png" width="475" alt="Demo profile with 17,329 RP, global rank 29 and Polish rank 3"> | <img src="https://raw.githubusercontent.com/h4z3fyx/RhythiaRank/assets/score-submitted.png" width="376" alt="Score submitted. 12 RP gained, 17,329 total, up two places to global rank 29"> |
| Compare your offline RP with the global and country leaderboards. | See RP gained and your new total as soon as the game saves the score. |

These previews use sample data. When the global rank arrives, the popup gives you the full display time to read it. You can also check **Last map** in the app.

## Getting started

1. Download the unsigned executable and run it on 64-bit Windows 10 or 11 with .NET Framework 4.8. No installer is needed.
2. Select an offline profile in Rhythia and play in Lock mode. Use a borderless or windowed display.
3. Choose a country and a map filter. Use **Display → Test both overlays** and switch back to the game to preview the result.
4. Click **Done** to keep the overlay running. Double-click the tray icon to reopen settings or right-click it to exit.

![Settings with sample data](https://raw.githubusercontent.com/h4z3fyx/RhythiaRank/assets/settings.png)

The overlay hides on Alt+Tab. Ranks are estimates based on active players. Ties share a position. The map filter only affects notifications. The game controls your actual RP. Autoplay and replay filtering depends on the markers in saved scores. Custom skins can affect menu detection.

## Fullscreen troubleshooting

If either overlay is missing, set Rhythia to **Windowed**, restore it from maximized, then choose **Display → Fit borderless**. Switch back to the game after pressing **Test both overlays**. Choose **Restore window** to undo the change. Exclusive fullscreen may hide overlays.

If the test works but ranks are missing on map selection, enable **Global rank** and **Display → Keep ranks visible during gameplay**. This bypasses automatic menu detection and keeps ranks visible while playing.

![Display options](https://raw.githubusercontent.com/h4z3fyx/RhythiaRank/assets/display.png)

## Your first speedrun

1. Select an offline profile in Lock mode. For a fair comparison, start each attempt with the same RP.
2. In Rhythia Rank, choose **Speedrun → Start**. The clock keeps running through menus and Alt+Tab. Use **Pause** and **Resume** if you need a break.
3. When you reach your target, click **Finish**. Choose **Save run** to keep the result or **Discard** to skip it.
4. Open **Recent runs** on the Speedrun screen to compare times, estimated global positions and RP gains. Use **Delete** to remove a saved run.

![Speedrun history with sample results](https://raw.githubusercontent.com/h4z3fyx/RhythiaRank/assets/speedrun.png)

Choose **Free run**, **Target rank** or **60 min**. Track RP per minute and your personal best. Click a saved run to inspect its rank splits. RP gained is the difference between the offline profile’s totals at Start and Finish. Use the same profile throughout. The ranked-only filter affects popups, so unranked plays can still affect your run if the game awards RP. A dash means a value was unavailable.

## Online

- **Private 1v1** — Pick a nickname and a 10, 30 or 60 minute duel. Click **Create 1v1** and share the room code privately. Your opponent enters the code and clicks **Join room**. Both players click **Ready** for a five-second countdown. The highest RP gain wins.
- **60 min challenge** — Earn as much RP as you can in one hour. Keep the app connected through the final 15 seconds. A positive result and a successful sync in that window are required to qualify.
- **Refresh top 20** — See the best qualifying runs from the past 30 days. These community results are unverified and use locally reported RP. The server controls the clock. Only updates received before time expires count.

Use the same offline profile throughout. You can hide the window while playing. Exiting the app ends your connection and you cannot rejoin the same session.

![Online lobby](https://raw.githubusercontent.com/h4z3fyx/RhythiaRank/assets/online.png)

## Privacy

Saved attempts stay in `%LOCALAPPDATA%\RhythiaRank\runs.json`. Earlier versions stored times in `runs.txt`. A screenshot of your history can reveal when you played.

The app reads the local Rhythia profile and scores without editing them. It checks a small strip of the game window in memory to recognize map selection. It requests leaderboard pages from Rhythia, including the selected country code for regional comparisons. Screen images and your offline profile name stay local. Online features use an anonymous Supabase session. When you play online, the server stores session identifiers, match timing, your chosen nickname and RP gain. Both duel participants can see each other’s nicknames and gains. Solo leaderboard entries are public. Use a nickname without personal information.

Automatic country selection uses the Windows region. **Detect** optionally checks your IP country with Cloudflare after confirmation. A VPN may change the result.

Download [RhythiaRank.exe directly](https://github.com/h4z3fyx/RhythiaRank/raw/refs/heads/main/RhythiaRank.exe) or use [GitHub Releases](https://github.com/h4z3fyx/RhythiaRank/releases/latest). [Software license](https://github.com/h4z3fyx/RhythiaRank/blob/assets/LICENSE) · [Nunito font license](https://github.com/h4z3fyx/RhythiaRank/blob/assets/OFL.txt)

