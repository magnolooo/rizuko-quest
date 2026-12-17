# ココちゃんのお城 v0.1

> **v0.1 未完成版 · Work in progress**  
> 题库和配音还在补充。N3、N2 和 N1 目前只有少量样题。没有录音的词句会尝试用设备朗读。  
> The course and audio are incomplete. N3, N2 and N1 each have a small sample of exercises. Where recordings are missing, the game uses device speech if available.

[Play in your browser](https://magnolooo.github.io/rizuko-quest/) · [Download the Agent Skill](https://github.com/magnolooo/rizuko-quest/raw/refs/heads/main/rizuko-quest.zip)

Choose your starting level. Try three daily quests and unlock a collectible card. Matching examples use prerecorded speech. Other prompts use device speech when available. Progress stays in this browser. No sign-in or API key required.

每天可以按自己喜欢的顺序练单词、情境和语法。三关都完成后，回到城堡开宝箱，收一张当天的单词卡。卡片有 S、R、SR、SSR 四档，卡面不含人物照片。

v0.1 有 434 道主线练习。N5 档 207 题，N4 档 206 题，覆盖 50 课的 299 个核心词和配套练习。N3、N2、N1 各 7 道样题，另各有 12 个主题加练词，优先用设备朗读。题库按学习主题自编，仅供试学，不代表完整教材或考试范围。第一次玩时自己选起点，之后可以在城堡里随时换级别。

## 在电脑上开始

**想先试一关？** [打开小镇](https://magnolooo.github.io/rizuko-quest/)，选一个等级就能开始。想离线玩，可以下载仓库，在浏览器中打开根目录的 `index.html`。

**想让 Agent 安装？** 选一个能在你电脑上读取本地文件、运行 Python 3 的 Agent，把[下载的 Skill 压缩包](https://github.com/magnolooo/rizuko-quest/raw/refs/heads/main/rizuko-quest.zip)交给它。下面两句话任选一句。

> 请解压这个日语 Skill 包，按 SKILL.md 用 Python 3 生成一份独立的 HTML，放在我能长期保留的位置。帮我打开，让我自己选级别。请保留已有存档。

> 我想从 N3 开始。请按包里的 SKILL.md 生成本地游戏并打开，告诉我下次从哪里进入。

选好起点，点「开始冒险」。答错的题会在本轮再出现，答对后第二天还会复习。可以在「单词口袋」看错题，在「知识地图」搜假名或释义，在「成长记录」看各阶段的练习情况。

## 下次怎么接着练

直接关掉页面即可。下次用**同一浏览器、同一入口**打开原文件，点击未完成的关卡。日常答题无需再调用 Agent。尽量别用无痕窗口，也不要在每次练习前重新生成文件。浏览器阻止保存时，页面会显示提示。

## 把入口放到 iPhone 主屏幕

直接用 Safari 打开[网页试玩版](https://magnolooo.github.io/rizuko-quest/)即可。下面是可选的局域网快捷入口。它只能启动游戏，无法在主屏幕显示进度。手机和电脑分别保存进度。

1. 手机和电脑连接同一个可信的家庭 Wi-Fi。让 Agent 按包内的 `references/iphone.md`为生成的 HTML 开启单页服务。电脑需要保持唤醒，服务也要一直运行。
2. 用 iPhone 相机扫描电脑本地生成的二维码，或在 Safari 打开 Agent 给出的完整地址。同一网络里拿到链接的人也能打开游戏页面，请保管好链接。
3. 点「分享」→「添加到主屏幕」。如果看到「作为网页 App 打开」，开启后点「添加」。
4. 从主屏幕图标打开，再开始练习。答完一题，退出后从同一图标重开，确认能续练。

## 常见问题

**手机打不开页面怎么办？** 检查电脑有没有休眠、服务是否仍在运行、两台设备是否在同一 Wi-Fi。重启服务时尽量复用原文件、原地址和端口。电脑上的文件路径不能直接在手机打开。

**进度怎么不见了？** 先找回原来的浏览器、文件和地址。Safari 和主屏幕入口可能各自保存记录。移动文件、更换地址或清除浏览器数据都可能导致原存档无法读取。

**没有声音怎么办？** 先检查音量和设备上的日语语音设置，再重新打开游戏。已有配音可离线播放，缺音时使用设备语音，部分声音需要联网。没有可用语音时仍可做文字练习。
