
<p align="center"><img width="720" height="450" src="https://private-user-images.githubusercontent.com/204115510/468479629-ce817971-ac0d-460c-bb03-0b10eda7b090.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzE2NjI1ODgsIm5iZiI6MTc3MTY2MjI4OCwicGF0aCI6Ii8yMDQxMTU1MTAvNDY4NDc5NjI5LWNlODE3OTcxLWFjMGQtNDYwYy1iYjAzLTBiMTBlZGE3YjA5MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIyMVQwODI0NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jOTczM2Y5ZmU1YTU4MmJmOGZkODY5NWZjZjIwNmU0ODRkZmYxMjdiY2Q1ZjQ5OGRiYjU0ZDVmMzY1NjAxZWZjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Da7bqdmLo0nNgjkOcHDXjiRYdpBy_M7S-ZnV5CtpbwM" /></p>

> [!WARNING]
The risk of receiving an infraction for using this and similar software is considered extremely low given server-client validation is easier to verify compared to an open-world game. However, there have been no documented reports of infractions using such softwares. While the application is implemented as a DLL that is loaded into the game process. Its function is limited to reading data.\
That said, this software does not comply with the game’s Terms of Service. By using it on official servers, you acknowledge and accept any associated risks. We cannot guarantee immunity from enforcement action by the publisher.

# Overview [![veritas](https://img.shields.io/badge/veritas-Discord-%235865F2.svg)](https://discord.gg/Y9kSnPk95H) [![GitHub Releases](https://img.shields.io/github/downloads/hessiser/veritas/total.svg)]()
## Loading the Overlay

The overlay requires the DLL to be loaded into the game process.  
After following the instructions in **[#loading](https://github.com/hessiser/veritas/wiki#loading)**, you will see an in-game notification confirming that the DLL has been successfully loaded and the server component has started.

## Opening the Overlay

Press **Ctrl + M** to access the overlay.  
A complete list of keybindings is available in **[#shortcuts](https://github.com/hessiser/veritas/wiki#shortcuts)**.

## Clients

Once the DLL is loaded, clients can be used for more detailed analysis.  
See **[#clients](https://github.com/hessiser/veritas/wiki#clients)** for more information.

## Troubleshooting

If you encounter any issues, crashes, or have questions, please review  
**[#troubleshooting](https://github.com/hessiser/veritas/wiki#troubleshooting)** before seeking additional support.

# More From Our Team
## Orexis
Tired of manually changing relics in-game? Wished relic loadouts existed? Look no further then! Here is [Orexis](https://github.com/hessiser/orexis)!

https://private-user-images.githubusercontent.com/204115510/553277227-df9e8482-bd21-4660-a418-b2676fd4ff68.mp4?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzE4MDQ4NjQsIm5iZiI6MTc3MTgwNDU2NCwicGF0aCI6Ii8yMDQxMTU1MTAvNTUzMjc3MjI3LWRmOWU4NDgyLWJkMjEtNDY2MC1hNDE4LWIyNjc2ZmQ0ZmY2OC5tcDQ_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjIyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIyMlQyMzU2MDRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0yZDQ4N2QwMTM5M2MxY2VmZDJhZDZhMTkzMmY4ODIzMzcyMmUyMmZlOTdlMDBkNzIwZDJlYzJlODE4MzhmZDcyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.8sOwzYgSHxF690piZO0xHa51LNHaLkfk0UJk8q3-cCk

# Loading
> [!CAUTION]
Never load DLLs from unknown sources.

> [!NOTE]
If experiencing `[Error] Client is damaged, please reinstall the client.` window, download this [DLL](https://github.com/hessiser/railway/releases/) and place in the game directory where `StarRail.exe` is as well.

> [!TIP]
Need help understanding game client version? Revision 5X, X being any number, means it is a beta client. Revision 0 is a production client. The beta happening at the same time as the production servers live uses the same major and minor versioning but differ in the revision version. Here's an example:\
MAJOR.MINOR.REVISION (e.g. 3.4.50; 3 - MAJOR; 4 - MINOR; 50 - REVISION).

## Method 1
### 1. Install the Loader

1. Navigate to the releases page and download the [DLL](https://github.com/hessiser/railway/releases).

2. Locate your game installation directory — this is the folder containing `StarRail.exe`.

3. Extract the downloaded files directly into the same directory where `StarRail.exe` is located.

---

### 2. Install the Plugin

1. Inside the same directory as `StarRail.exe`, create a new folder named `plugins`.

2. Navigate to the plugin releases page and download the [DLL](https://github.com/hessiser/veritas/releases).

3. Place the downloaded `.dll` file inside the `plugins` folder you created.

Your directory structure should look similar to:

```
StarRail.exe
<other game files>
umpdc.dll
plugins/
    veritas.dll
```

## Method 2
- Download `veritas.dll` from [Releases](https://github.com/hessiser/veritas/releases) and rename it either to `xluau.dll` or `astrolabe.dll` and place in the game directory where `StarRail.exe` is. The DLL will be loaded when the game is launched.

## Method 3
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