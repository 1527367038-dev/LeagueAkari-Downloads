# League Akari · 海斗查分版

Windows x64 便携版，基于 [League Akari](https://github.com/LeagueAkari/LeagueAkari) 的非官方修改版。本仓库仅用于分发程序。

**[下载 Windows 便携版 ZIP](https://github.com/1527367038-dev/LeagueAkari-Downloads/releases/latest/download/LeagueAkari-Hexdata-win-x64.zip)** · [版本说明和 SHA-256 校验值](https://github.com/1527367038-dev/LeagueAkari-Downloads/releases/latest)

## 第一次使用

1. 下载上方 ZIP。发布页自动生成的 Source code 只包含本仓库的说明文件和许可证。
2. 右键选择「全部解压」，保留所有子目录。升级时请先退出旧版，解压到新文件夹。
3. 登录英雄联盟客户端，双击解压目录中的 **LeagueAkari.exe**，等待连接。

## 功能

- **海斗查分**　进入玩家详情页，点击「海斗查分」。程序会在第三方 Hexdata 页面自动填入该玩家的游戏 ID，登录后可查询本区估算分。使用此功能时，第三方页面可以读取该 ID。
- **排位分记录**　打开「工具集」→「排位分记录」，按账号、模式、赛季或日期筛选单双排和灵活组排记录。保持程序运行以记录结算变化。补录只能获取客户端仍提供的历史，部分场次可能缺少分数变化。

## 下载与校验

本版本未进行 Windows 代码签名。请核对下载来源和校验值。若系统提示风险，请先停止运行并检查文件。可在下载目录打开 PowerShell 运行以下命令，将结果与发布页的 SHA-256 对比。

```powershell
Get-FileHash .\LeagueAkari-Hexdata-win-x64.zip -Algorithm SHA256
```

原项目 © 2026 Hanxven，采用 [MIT 许可证](LICENSE)。本版本由社区修改，非原项目官方发布。
