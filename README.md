# CloudPlayer Releases

CloudPlayer 的公开下载与自动更新仓库，只存放正式版本的发布资产；源码仓库保持私有。

## 当前版本

**[v1.1.6](https://github.com/grazesue-beep/CloudPlayer-Releases/releases/tag/v1.1.6)** — 2027-01-02 发布，支持 Windows 10/11 x64。

本版主要变化：

- **播放详情页流体弥散背景渲染（默认「流体弥散 · 绚丽流动」）**：基于当前封面采样并大半径高斯模糊生成流体色彩场，通过三层反向旋转、径向漩涡与域扰动实时融合，100% 忠实保留封面真实色调与暗部比例（不凭空产生杂色）；采用连续浮点 + `480×270` 无周期 IGN 抖动上采样消除条纹与色带，支持切歌平滑过渡；可在「设置 → 背景皮肤 → 详情页背景 → 无背景图渲染」中切换 **流体弥散 · 绚丽流动**（默认）、**流体弥散 · 深邃沉稳** 与 **经典线性渐变**。
- 包含 v1.1.5 的本地歌曲列表悬停快捷操作与提示、播放列表抽屉 UI 整理、“显示真实排序”常驻开关及状态记忆，以及更早版本的全部功能与修复。

完整更新说明和校验值见 [v1.1.6 Release](https://github.com/grazesue-beep/CloudPlayer-Releases/releases/tag/v1.1.6)。

## 下载

| 形态 | 文件 | 说明 |
|---|---|---|
| 安装版（新用户推荐） | [CloudPlayer-win-Setup.exe](https://github.com/grazesue-beep/CloudPlayer-Releases/releases/latest/download/CloudPlayer-win-Setup.exe) | 按提示安装到当前用户目录 `%LOCALAPPDATA%\CloudPlayer`，创建开始菜单 / 桌面快捷方式，无需管理员权限。 |
| 便携版 | [CloudPlayer-win-Portable.zip](https://github.com/grazesue-beep/CloudPlayer-Releases/releases/latest/download/CloudPlayer-win-Portable.zip) | 解压到有写入权限的目录，运行根目录 `CloudPlayer.exe` 或 `Start-CloudPlayer-Clean.cmd`。 |

- **便携版数据位置**：程序根目录的 `.cloudplayer-state`（与 `CloudPlayer.exe`、`Update.exe`、`current/` 同级），升级不会清理。
- **安装版数据位置**：安装根目录 `%LOCALAPPDATA%\CloudPlayer`。卸载安装版时 Velopack 可能连同安装目录一起清理，需要保留数据请提前备份或使用便携版。
- 不要单独运行 `current/` 里的 exe，也不要删除 `Update.exe`、`packages/`、`.portable`（便携版）或 `.cloudplayer-state`。首次使用为空曲库、空队列，不会自动扫描系统音乐文件夹。
- 尚未配置代码签名，Windows 可能提示“未知发布者”；如安全软件拦截安装版，请改用便携版。如遇 SmartScreen 提示，请确认下载来源为本仓库。

校验文件随每个 Release 提供：`CloudPlayer-win-Portable.zip.sha256`、`CloudPlayer-win-Portable.zip.sha512`、`CloudPlayer-win-Setup.exe.sha256`。在 PowerShell 中可这样核对：

```powershell
Get-FileHash .\CloudPlayer-win-Portable.zip -Algorithm SHA256
Get-FileHash .\CloudPlayer-win-Portable.zip -Algorithm SHA512
Get-FileHash .\CloudPlayer-win-Setup.exe -Algorithm SHA256
```

## 每个正式版本的发布资产（8 个）

| 资产 | 用途 |
|---|---|
| `CloudPlayer-win-Setup.exe` | Windows x64 安装程序 |
| `CloudPlayer-win-Portable.zip` | Windows x64 便携包（解压即用） |
| `CloudPlayer-<version>-full.nupkg` | Velopack 完整更新包，应用内更新使用 |
| `releases.win.json` | Velopack 静态更新 feed，只列当前版本 Full 包 |
| `update.xml` | 旧 AutoUpdater.NET 客户端（1.0.2 及更早）的桥接 AppCast |
| `CloudPlayer-win-Portable.zip.sha256` / `.sha512`、`CloudPlayer-win-Setup.exe.sha256` | 对应文件校验值 |

- 自 v1.1.2 起固定 **full-only**：不生成、不上传、不在 feed 列出 delta 增量包；所有应用内更新都直接下载当前版本的完整包。
- 每个 Release 都发布为正式版（非 draft、非 prerelease），`releases/latest` 指向最新正式版；`releases.win.json` 仅列当前 Latest 对应的 Full 包，且该 nupkg 必须位于同一个 Release。
- 历史 Release 及资产保留用于旧版本下载；旧客户端更新始终通过 `releases/latest` 获取当前版本。

## 自动更新

- **v1.0.3 及以后的 Velopack 客户端**只读取静态 feed，不调用 GitHub API：

  ```text
  https://github.com/grazesue-beep/CloudPlayer-Releases/releases/latest/download/releases.win.json
  ```

- **v0.1.1～v1.0.2 的旧 AutoUpdater.NET 客户端**继续读取：

  ```text
  https://github.com/grazesue-beep/CloudPlayer-Releases/releases/latest/download/update.xml
  ```

  `update.xml` 指向 `CloudPlayer-win-Portable.zip`，旧更新器会解压覆盖原便携目录并保留 `.cloudplayer-state`。

- 发现新版本后由应用内更新窗口提示，可下载后选择“立即重启并更新”或“稍后”；升级只替换 `current/`，不会清理曲库、歌单、收藏、设置、播放历史或登录会话（安装版卸载除外，见上文）。
- `v0.1.0` 及更早版本写死旧私有更新源，需要手动下载本仓库最新包安装或迁移。
- 更新前没有自动备份 / 回滚；请保持网络稳定并确保磁盘空间充足。当前没有“跳过此版本”或提醒间隔设置。

## 历史版本

- **v1.1.6**（2027-01-02）：播放详情页纯算法「流体弥散」背景渲染方案（默认「流体弥散 · 绚丽流动」，支持绚丽/深邃/经典三模式切换与切歌平滑过渡）。
- **v1.1.5**（2027-01-02）：本地歌曲悬停快捷操作与提示、播放列表抽屉 UI 整理、“显示真实排序”常驻开关及状态记忆。
- **v1.1.4**（2027-01-02）：侧边栏展开 / 折叠状态持久化。
- **v1.1.3**（2027-01-02）：WASAPI 独占切歌格式变化自动重协商。
- **v1.1.2**（2027-01-01）：音乐库图标填充残留修复；更新源固定 full-only。
- **v1.1.0**（2027-01-01）：侧边栏改版、五种选中高亮动画、页面冻结折叠动画、音乐库首次加载过渡。
- 更早版本及完整说明见 [Releases](https://github.com/grazesue-beep/CloudPlayer-Releases/releases)。

## 版本规则

- 版本号使用三段式 `x.y.z`（tag 为 `vx.y.z`，如 `v1.1.5`）；不要复用或覆盖已发布的版本号和资产。
- 旧版桥接 `update.xml` 中的版本为四段式 `x.y.z.0`，checksum 为最终 Portable.zip 的 SHA-512。
- 发版与更新机制的内部文档（`docs/release-and-updates.md`、`docs/velopack-migration.md`）位于私有源码仓库，不在本仓库分发。
