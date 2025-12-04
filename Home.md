# Welcome to the veritas wiki!
![image](https://github.com/user-attachments/assets/ce817971-ac0d-460c-bb03-0b10eda7b090)

# Disclaimer
> [!NOTE]
tl;dr: They are not looking to give any infractions for using this and are neutral about its operation since it doesn't modify the game state and just reads the data. They don't give infractions anymore if anticheat is triggered due to it previously being highly stringent and anti-consumer (refer to incidents of false-positive bans during the release period of the game alienating users). Infractions are only given out when they detect abnormal behavior on their game servers, which this software cannot cause. The risk of an infraction for using this is virtually zero. And yes, we ourselves use this on official servers.

This is not technically in compliance with the Terms of Services of the game, and by using this build on official servers, you are accepting the risks. However, this is intended to not mutate game state and only reads the data, and so there has not been any reported infractions while using this on official servers (Dec 2025). However, we cannot guarantee your safety from the publishers. At the very most, there are actual DLL cheats that are more popular on GitHub that are actively being used on official servers for your information.

We do not know the thinking of this small indie company, but they do not seem to care for anything operating on this level. It does not make sense for them to remove potential consumers over this because it doesn't affect the game operation in a way that affects their revenue. Cosmetic mods and memory modifications that do give unfair advantages are the ones that can affect revenue, and thus are the ones prone to receiving infractions.

# Overview [![veritas](https://img.shields.io/badge/veritas-Discord-%235865F2.svg)](https://discord.gg/Y9kSnPk95H) [![GitHub Releases](https://img.shields.io/github/downloads/hessiser/veritas/total.svg)]()
The game needs to load the DLL for the overlay. When the DLL has been loaded, like instructed in [#loading](https://github.com/hessiser/veritas/wiki#loading), there will be a notification in-game, which indicates the DLL has been loaded and the server has started. To access the features of the DLL, use the shortcut `Ctrl` + `M`. Additional shortcuts can be found in [#shortcuts](https://github.com/hessiser/veritas/wiki#shortcuts). When the DLL is loaded, clients can be used for more detailed analysis, which can be found in [#clients](https://github.com/hessiser/veritas/wiki#clients). If there are any issues, questions, or crashes consult [#troubleshooting](https://github.com/hessiser/veritas/wiki#troubleshooting) first.

# Loading
> [!CAUTION]
Never load DLLs from unknown sources. If you just directly came to this section and are still lost after reading, the [#overview](https://github.com/hessiser/veritas/wiki#overview) exists.

## Method 1
- Download `veritas.dll` from [Releases](https://github.com/hessiser/veritas/releases) and rename it either to `xluau.dll` or `astrolabe.dll` and place in the game directory where `StarRail.exe` is. The DLL will be loaded when the game is launched.
- If you are experiencing `[Error] Client is damaged, please reinstall the client.` window, download this [DLL](https://github.com/hessiser/railway/releases/tag/0.1.0) and place in the game directory where `StarRail.exe` is as well. If that doesn't work, follow Method 2

## Method 2
- Do not put anything in the game folder; it will not work. Download `veritas.dll` from [Releases](https://github.com/hessiser/veritas/releases). Read the instructions of [genshin-utility](https://github.com/lanylow/genshin-utility) CAREFULLY, and then download the zip archive. Unzip the archive, and inside the folder, replace the `library.dll` with this DLL by renaming it to that. Follow genshin-utility's instructions to load.

# Shortcuts
- `Ctrl` + `M` to toggle menu
- `Ctrl` + `H` to hide the UI
- `Ctrl` + `+` to zoom in
- `Ctrl` + `-` to zoom out
- `Ctrl` + `0` to reset zoom

# Clients
## [Firefly Analytics](https://sranalysis.kain.id.vn/) ([Mirror](https://sr-analysis.vercel.app/)) by [Kain](https://github.com/AzenKain/)
![image](https://github.com/user-attachments/assets/a65c7149-47a8-4776-b0fb-903e13cc184a)
1. Click `Connection Setting` in the top headerbar.
2. Click the `Connect` button, and it should display `Status: Connected`.

## veritas-app (🪦In loving memory🪦 20XX-2025)
# Troubleshooting
- **The in-game overlay is not showing.**

  Disable any other apps that uses an overlay with the game (e.g. Discord) and restart the game.

- **The in-game overlay is not being recorded by Open Broadcaster Software Studio (OBS Studio).**

  1. Run OBS with administrator privileges.

  2. <img width="750" height="530" alt="image" src="https://github.com/user-attachments/assets/3fc1ced6-b852-4f31-b657-c50496b709e3" />

     - **If creating a new capture**:  
       In the `Sources` dock window, click the `Add Source` button and click the `Game Capture` menu button.  
       In the `Create/Select Source` popup modal window, click the `Ok` button to go to the `Properties for 'Game Capture'` window.  
       Configure the `Mode` dropdown box to your preference.

     - **If modifying an existing capture**:  
       In the `Sources` dock window, click the `Open Source Properties` button to open the `Properties for 'Game Capture'` window.

  3. <img width="722" height="610" alt="image" src="https://github.com/user-attachments/assets/e2c6e2dc-9db0-4069-8967-f368b57e0f86" />

       In the `Properties for 'Game Capture'` window, scroll down and enable the `Capture third-party overlays (such as steam)` checkbox and click the `Ok` button to save the properties.

- **The game is not processing keyboard/mouse inputs.**

  If your mouse is hovering over the overlay, it will consume all mouse inputs. If the overlay is taking keyboard inputs, it will consume all keyboard inputs as well. Either move your mouse away or click around the overlay, or use the hide UI shortcut.

- **How do I reset my graphs?**

  Double-click the graph to reset. Alternatively, can delete `persistence` in `appdata/local/veritas/data` and restart.

- **Firefly Analytics is not connecting to the server.**

  Try a different internet browser.

- **Can I use this on the official servers?**

  You did not read/understand the [#disclaimer](https://github.com/hessiser/veritas/wiki#disclaimer). Please read again slowly and carefully.

- **The in-game notification says veritas has been disabled.**

  That means the DLL has become incompatible with the latest game version. Let us know, if we haven't been alerted already.

- **The game just crashed.**

  Do not restart the game, and attach `veritas.log.debug` either in the Discord or in [Issues](https://github.com/hessiser/veritas/issues). Please use the existing issues template WITH a title. This helps provide keywords to be searched for. If you already restarted the game, try to replicate the crash and immediately attach the debug log.

- **Flagged as a virus.**

  You can verify the authenticity of a release by checking the [release metadata](https://api.github.com/repos/hessiser/veritas/releases/latest), ensuring that the `login` used was `github-actions[bot]`. That confirms the build was created from the public repository and has not been tampered with. The plugin uses techniques that are often used maliciously, which may cause it to be flagged as a virus. **For your safety, only download releases from this repository or from [Nushen's fork](https://github.com/NuShen1337/DamageLogger)**. Avoid downloading from unknown sources.

- **I don't understand. How do I-?**

  We live in the 21st century and hopefully not in a region of the world where you're restricted from accessing LLMs like ChatGPT and DeepSeek. If you somehow did not resolve your issue by inputting this entire page to it or using a search engine like Google Chrome for a lower energy cost, then we'll be happy to help so long as you attempted to 😊.

# Afterword
A special thanks to the developers and [referenced](https://github.com/hessiser/veritas/blob/main/REFERENCES.md) works that made this possible. This project was conceived in a day of me having the [idea](https://streamable.com/y87nfq) on March 18, 2025, which is 3 years since I wrote something. It was an idea that I thought someone more capable than me would have done already. I told myself, "If I couldn't do this in one day, then it was clear that others tried; thus, it was not remotely possible." Well, I ended up surprising myself, as you see here! Be the change you want to see 😊.