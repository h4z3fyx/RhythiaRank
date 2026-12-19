# Rhythia Rank

[**Download Rhythia Rank for Windows (.exe)**](https://github.com/h4z3fyx/RhythiaRank-Releases/raw/refs/heads/main/RhythiaRank.exe) · [SHA-256](SHA256SUMS.txt)

**Rhythia Rank is an independent project. We are not affiliated with, endorsed by, or sponsored by Capo Games.**

See where your offline RP would put you on the global and country leaderboards. After each completed map, a short popup shows the change in your RP total and estimated position. No scores are uploaded.

The overlay hides when you switch away from Rhythia, including when you open the Alt+Tab switcher.

## Getting started

1. Download the unsigned executable and run it on 64-bit Windows 10 or 11 with .NET Framework 4.8. No installer is needed.
2. Select an offline profile in Rhythia and play in Lock mode. Use a borderless or windowed display.
3. Choose a country and a map filter. Use **Test popup** and switch back to the game to preview the result.
4. Click **Done** to keep the overlay running. Double-click the tray icon to reopen settings or right-click it to exit.

![Settings with sample data](settings.png)

Ranks are estimates based on active players. Ties share a position. The map filter only affects notifications. The game controls your actual RP. Autoplay and replay filtering depends on the markers in saved scores. Custom skins can affect menu detection.

## Files

| File | Purpose |
| --- | --- |
| [RhythiaRank.exe](RhythiaRank.exe) | Run the Windows overlay. No installer required. |
| [SHA256SUMS.txt](SHA256SUMS.txt) | Compare this checksum with the downloaded executable. |
| [settings.png](settings.png) | Preview the settings before downloading. |
| [LICENSE](LICENSE) | License for the application. |
| [OFL.txt](OFL.txt) | License for the embedded Nunito typeface. |
| [README.md](README.md) | Download instructions, usage and privacy notes. |

## Privacy

The app reads the local Rhythia profile and scores without editing them. It checks a small strip of the game window in memory to recognize map selection. It requests leaderboard pages from Rhythia, including the selected country code for regional comparisons. Your player name, scores and screen images stay on your PC.

Automatic country selection uses the Windows region. **Detect** optionally checks your IP country with Cloudflare after confirmation. A VPN may change the result.

This repository contains downloads only. [Software license](LICENSE) · [Nunito font license](OFL.txt)
