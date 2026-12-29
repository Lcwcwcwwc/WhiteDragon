# 白龙娘 · WhiteDragon

一只住在 Windows 桌面上的小白龙。把她拖到屏幕右边，她会靠墙坐下。连上 Codex 后，她会在任务进行时埋头工作，需要你确认时挥手，任务完成时悄悄庆祝。

**[下载 Windows x64 版 · v1.0.4（6.32 MiB）](https://github.com/Lcwcwcwwc/WhiteDragon/releases/download/v1.0.4/WhiteDragon-v1.0.4-win-x64.zip)**　·　[版本说明与校验值](https://github.com/Lcwcwcwwc/WhiteDragon/releases/latest)　·　[反馈问题](https://github.com/Lcwcwcwwc/WhiteDragon/issues)

![白龙娘的 Persistent 形态，左侧站立托球，右侧靠墙坐下](images/idle-preview.png)

## 第一次见面

1. 下载上面的 `WhiteDragon-v1.0.4-win-x64.zip`，将整个压缩包解压到一个独立文件夹。请保留 `WhiteDragon.exe` 旁的 `WebView2` 文件夹。
2. 双击 `WhiteDragon.exe`。她会出现在桌面右下角。**只想养桌宠，可以跳过 Codex 设置。**
3. 右键点她，试试「当前形态」里的七种外观，或在「桌宠大小」里选择 50%、75%、100%、125%。右键菜单也可以退出。

需要 64 位 Windows、[.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) 和 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。本版未做数字签名，不设置开机启动。

> 请下载文件名以 `win-x64.zip` 结尾的附件。GitHub 自动生成的「Source code」压缩包只包含本页说明和预览图。

## 试试这些动作

| 你做什么 | 她的反应 |
| --- | --- |
| 拖到屏幕最右边，再往右推一小段 | 靠墙坐下。向左拖出来，她会重新站起。 |
| 轻点尾巴 | 红着脸把尾巴藏起来，再慢慢探出尾尖。 |
| 靠墙后点头或身体 | 视形态打盹、挥手、打拍子，或展开金翼。 |
| 切到 Ultra 或 Persistent，点一下星空球 | 展开星环。Persistent 的球顶还会燃起紫焰。 |

![七种形态的工作动作，各自展示站立和靠墙两种姿势](images/work.png)

## 让她提醒你看 Codex

1. 在本机登录 Codex 桌面版，打开一个已保存的本地对话。复制该对话的 ID。如果复制的是对话链接，只取其中形如 `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` 的 UUID。
2. 在 `WhiteDragon.exe` 旁新建 `thread.txt`，只写入这个 UUID 并保存。请检查扩展名，避免保存成 `thread.txt.txt`。
3. 启动或重启桌宠，右键选择「当前形态」→「跟随对话档位」。有任务进行、等待确认或有未读结果时，头顶会出现气泡。没有提醒时，气泡会隐藏。

点气泡展开列表，滚轮翻看其他任务，点卡片回到对应对话。按 Esc 收起列表。点脚下的收纳按钮可以隐藏整叠通知，点铃铛恢复。收起通知后，她仍会用动作提示进度。

![模拟任务通知，左边为单条气泡，右边为多条展开状态](images/cards.png)

**隐私提示**　`thread.txt` 用来确定本机账号范围。联动会只读查看该账号下多个未归档桌面对话的名称、档位、未读状态和任务事件。录屏或共享屏幕前，建议先收起通知。请勿公开对话 ID、聊天记录或登录信息。

- **关闭联动**　退出桌宠，移走程序目录和上一级目录中供桌宠使用的 `thread.txt`，再重新启动。程序优先使用同级文件，找不到时会检查上一级。
- **提醒有延迟**　进度取决于本机 Codex 写入的记录。很短的任务可能来不及显示，客户端更新也可能影响识别。请回到 Codex 处理确认或审批。
- **从桌宠发消息**　靠近她，点脚下左侧按钮输入消息。发送会调用本机已登录的 Codex，可能消耗账号额度。此版本请求 `gpt-6.3-astra`，需账号和客户端支持。中文听写与朗读依赖 Windows 语音组件，听写还需要麦克风权限。

## 关于项目

白龙娘是独立制作的非官方桌宠，与 OpenAI 无隶属或合作关系。相关名称与商标归各自权利人所有。发行包内附有 WebView2 组件的许可和声明。

本仓库提供使用说明、预览图和 Windows 成品下载。反馈问题时，请附上桌宠版本、Windows 版本和复现步骤，并遮盖截图中的个人信息。
