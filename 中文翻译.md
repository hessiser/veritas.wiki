# 欢迎来到 veritas 维基！
![image](https://github.com/user-attachments/assets/ce817971-ac0d-460c-bb03-0b10eda7b090)

# 免责声明
请阅读游戏服务条款的第 3.IV 节。本工具不符合这些条款，在官方服务器上使用该构建即表示你接受相应风险。此插件的设计目标是不改变游戏状态，仅仅读取数据，因此截至 2025 年 8 月（自 2025 年 3 月以来），在官方服务器上使用它尚未出现违规报告。  
但是，我们不能保证你完全不会受到发行商的制裁。实际上，在 GitHub 上有更受欢迎的 DLL 作弊程序正在被用于官方服务器（仅供参考）。使用该插件的战斗数据会被监控。  
（更新：自 3.5.0 起，AC 内核驱动据称已更新为与其他发行商的游戏相同。）

# 概览 [![GitHub Releases](https://img.shields.io/github/downloads/hessiser/veritas/total.svg)]()
游戏需要加载 DLL 以实现覆盖层，就像 Discord 的覆盖层一样。当 DLL 被加载后，按照 [#loading](https://github.com/hessiser/veritas/wiki#loading) 中的说明，游戏内会显示一条通知，提示 DLL 已加载并且服务器已启动。  
要访问 DLL 的功能，请使用快捷键 `Ctrl` + `M`。更多快捷键见 [#shortcuts](https://github.com/hessiser/veritas/wiki#shortcuts)。当 DLL 加载完成后，可以使用客户端进行更详细的分析，见 [#clients](https://github.com/hessiser/veritas/wiki#clients)。如遇问题、疑问或崩溃，请先查看 [#troubleshooting](https://github.com/hessiser/veritas/wiki#troubleshooting)。

# 加载
🟡 警告：切勿从未知来源加载 DLL。如果你直接跳到这一节且仍然迷惑，请先查看 [#overview](https://github.com/hessiser/veritas/wiki#overview)。

## 官方服务器
- 从 [Releases](https://github.com/hessiser/veritas/releases) 下载 `veritas.dll`。仔细阅读 [genshin-utility](https://github.com/lanylow/genshin-utility) 的说明，然后下载压缩包。解压缩后，在文件夹中将 `library.dll` 替换为本 DLL，并将其重命名为该名称。

## 私服
- 从 [Releases](https://github.com/hessiser/veritas/releases) 下载 `veritas.dll`，并重命名为 `xluau.dll` 或 `astrolabe.dll`，然后放入游戏目录中 `StarRail.exe` 所在的位置。启动游戏时会自动加载该 DLL。

# 快捷键
- `Ctrl` + `M` 打开/关闭菜单
- `Ctrl` + `H` 隐藏界面
- `Ctrl` + `+` 放大
- `Ctrl` + `-` 缩小
- `Ctrl` + `0` 重置缩放

# 客户端
## [Firefly Analytics](https://sranalysis.kain.id.vn/) （[镜像](https://sr-analysis.vercel.app/)） by [Kain](https://github.com/AzenKain/)
![image](https://github.com/user-attachments/assets/a65c7149-47a8-4776-b0fb-903e13cc184a)
1. 点击顶部工具栏的 `Connection Setting`。  
2. 点击 `Connect` 按钮，状态应显示为 `Status: Connected`。

## veritas-app (🪦怀念🪦 20XX-2025)

# 故障排查
- **游戏内覆盖层未显示。**  

  禁用其他会与游戏同时使用覆盖层的应用（如 Discord），然后重启游戏。

- **OBS Studio 未捕捉到覆盖层。**  

  1. 以管理员权限运行 OBS。  
  2. <img width="750" height="530" alt="image" src="https://github.com/user-attachments/assets/3fc1ced6-b852-4f31-b657-c50496b709e3" />  

     - **新建捕捉源时**：  
       在 `Sources` 窗口中，点击 `Add Source` → `Game Capture`。  
       在 `Create/Select Source` 弹窗中点击 `Ok` 进入 `Properties for 'Game Capture'` 窗口。  
       根据需要配置 `Mode` 下拉框。  

     - **修改已有捕捉源时**：  
       在 `Sources` 窗口中，点击 `Open Source Properties` 进入 `Properties for 'Game Capture'` 窗口。  

  3. <img width="722" height="610" alt="image" src="https://github.com/user-attachments/assets/e2c6e2dc-9db0-4069-8967-f368b57e0f86" />  

     在 `Properties for 'Game Capture'` 窗口中，向下滚动并勾选 `Capture third-party overlays (such as steam)`，点击 `Ok` 保存。  

- **游戏未响应键鼠输入。**  

  如果鼠标悬停在覆盖层上，它会拦截鼠标输入。同样，若覆盖层接管键盘，它也会拦截键盘输入。可尝试移开鼠标或点击覆盖层周围，或使用隐藏 UI 的快捷键。  

- **如何重置图表？**  

  双击图表即可重置。或者删除 `appdata/local/veritas/data` 中的 `persistence` 文件并重启。  

- **Firefly Analytics 无法连接服务器。**  

  尝试使用不同的浏览器。  

- **可以在官方服务器使用吗？**  

  你没有阅读或理解 [#免责声明](https://github.com/hessiser/veritas/wiki#disclaimer)。请再次慢慢仔细阅读。  

- **游戏内通知提示 veritas 已被禁用。**  

  说明 DLL 已与最新的游戏版本不兼容。如我们尚未得知，请告知我们。  

- **游戏崩溃了。**  

  请不要立即重启游戏，将 `veritas.log.debug` 文件上传至 Discord 或 [Issues](https://github.com/hessiser/veritas/issues)。如果已经重启，请尝试复现崩溃并立即上传日志。  

- **被标记为病毒。**  

  你可以通过检查 [release metadata](https://api.github.com/repos/hessiser/veritas/releases/latest) 验证发布的真实性，确保 `login` 为 `github-actions[bot]`。这确认了构建来自公共仓库且未被篡改。插件使用了一些常被恶意程序使用的技术，因此可能被误报为病毒。  
  **为安全起见，仅从本仓库或 [Nushen 的 fork](https://github.com/NuShen1337/DamageLogger) 下载发布文件。** 避免从未知来源下载。  

- **我不明白。我该怎么做？**  

  我们生活在 21 世纪，希望你不在无法访问 ChatGPT、DeepSeek 等大模型的地区。如果你无法通过把整页内容输入它，或者用 Chrome 搜索就能解决的问题来解决，那么我们很乐意帮助，只要你尝试过 😊。  

# 后记
特别感谢开发者和 [参考](https://github.com/hessiser/veritas/blob/main/REFERENCES.md) 的作品让本项目成为可能。该项目诞生于 2025 年 3 月 18 日，那是我三年来第一次写点东西的灵感日子。我曾经以为更有能力的人早已完成类似的项目。我告诉自己：“如果我一天内做不到，那说明别人也试过了，这根本不可行。”结果，正如你所见，我自己都被惊到了！  
成为你想看到的改变吧 😊。
