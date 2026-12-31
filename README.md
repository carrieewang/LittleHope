<p align="center"><strong>简体中文</strong>　·　<a href="./README.en.md">English</a></p>

<p align="center"><img src="./Images/icon.png" width="96" alt="Little Hope"></p>
<h1 align="center">Little Hope</h1>
<p align="center">给每天留点小期待。</p>
<p align="center"><a href="https://github.com/carrieewang/LittleHope/releases/download/v0.4.1-beta.1/LittleHope-0.4.1-arm64-beta.dmg"><strong>下载 DMG · 0.4.1 内测版</strong></a>　·　<a href="https://github.com/carrieewang/LittleHope/releases/tag/v0.4.1-beta.1">版本说明</a>　·　<a href="https://github.com/carrieewang/LittleHope/issues/new">反馈问题</a></p>

> Apple 芯片 · macOS 13+ · 免费，无条数限制。此内测版尚未公证，首次打开可能被拦截。**[查看安装和放行步骤](#如果-macos-阻止打开)**

![桌面月历用滑雪图标标出 1 月 21 日。菜单栏显示距离北海道之行还有 22 天。](./Images/zh/overview.png)

## 在菜单栏看倒计时

悬停查看，移开收起。单击 👻 可以固定面板，点面板外即可关闭。用左右箭头切换事件，点日历图标展开 Emoji 月历。点时钟可回看最近 5 条历史记录，更多记录在「查看全部」里。

![深色模式下，菜单栏倒计时面板展开了 1 月的 Emoji 月历](./Images/zh/menu.png)

## 添加桌面小组件

macOS 14 或更高版本上，先打开一次 App，再右键点桌面 →「编辑小组件」→ 搜索 Little Hope → 添加「Emoji 月历」。

<p align="center"><img src="./Images/zh/desktop.png" width="600" alt="桌面 Emoji 月历和菜单栏里的北海道倒计时"></p>

## 在月历里选一天

从「… → 打开 Little Hope」进入主窗口。选中日期，点右上角的 **＋**，再写下事件名称。比如把 ⛷️ 放在 1 月 21 日，桌面月历也能看到这趟旅行。

![在主窗口选择日期，查看即将到来的聚餐、生日、音乐会和旅行](./Images/zh/library.png)

## 提前一天提醒我

给生日选「每年」和「提前一天」，再定好时间。首次开启提醒时，请允许系统通知。按 <kbd>⌘</kbd> + <kbd>,</kbd> 打开设置，可以更换菜单栏图标、调节透明度，或在「跟随系统」「简体中文」和「English」之间切换。

![左侧是生日提醒，右侧是语言、菜单栏图标和外观设置](./Images/zh/edit.png)

---

### 安装与首次打开

**仅限 Apple 芯片 Mac。** 主应用需要 macOS 13 或更高版本，桌面小组件需要 macOS 14 或更高版本。本版使用本地临时签名，尚未提交 Apple 公证。下载成功后，macOS 仍可能阻止首次打开。

1. 下载 `LittleHope-0.4.1-arm64-beta.dmg`。
2. 双击 DMG，把 Little Hope 拖到「应用程序」，然后推出磁盘映像。升级时沿用原安装位置。
3. 从访达的「应用程序」双击 **Little Hope**。如果窗口正常出现，安装就完成了。

<p align="center"><img src="./Images/install.png" width="520" alt="把 Little Hope 拖进应用程序"></p>

### 如果 macOS 阻止打开

**先看提示。** 如果提示 App 已损坏、包含恶意软件或会损害电脑，请停止安装，不要继续放行。删除这份文件并联系发送者。若只提示无法验证开发者，或 Apple 无法检查 App 是否含有恶意软件，请先关闭提示，确认来源可信、文件未经修改，再决定是否继续。

1. **核对文件。** 先向发送者独立确认下方 SHA-256 值。若文件保存在「下载」且未改名，可在「终端」运行下面的只读命令。输出开头的 64 位字符应与校验值完全一致。若不一致或无法确认来源，请停止。校验一致只说明文件相同，不能替代 Apple 公证。

   ```sh
   shasum -a 256 ~/Downloads/LittleHope-0.4.1-arm64-beta.dmg
   ```

   **0.4.1 内测版 SHA-256**
   `cc416c781f8b3fb7069e071cebcabd2b5b8e36c2e42084da781ed303396b5325`

2. **找到提示。** 在尝试打开后 **1 小时内**，点屏幕左上角  →「系统设置」→「隐私与安全性」（部分版本叫「隐私与安全」），向下滚动到「安全性」，找到写着 **Little Hope** 的提示。
3. **仅允许这一个 App。** 点「仍要打开」。如果先看到「打开」，点它后再选「仍要打开」。按提示输入 Mac 登录密码或使用触控 ID，若再次弹出确认框，点「打开」。之后通常可以直接双击启动。
4. **没看到按钮？** 回到「应用程序」再双击一次 Little Hope，然后立即回到上面的设置页面。若仍没有按钮，或 Mac 受学校、公司管理，请联系管理员或等待公证版。无需关闭系统安全功能。

[Apple 的首次打开说明](https://support.apple.com/zh-cn/102445) · [找不到「仍要打开」时](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)

关闭主窗口后，👻 仍留在菜单栏。完全退出请选「… → 退出 Little Hope」。

[更新记录](./CHANGELOG.md) · [本地数据与隐私](./PRIVACY.md) · [English](./README.en.md) · [@carrieewang](https://github.com/carrieewang)
