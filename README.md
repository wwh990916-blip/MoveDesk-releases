# MoveDesk 发布仓

MoveDesk（Windows 换机迁移工具）的**安装包和更新清单**放在这里。程序启动时从本仓库的 Releases 检查更新：
有新版本会自动下载、校验（SHA-256 + 发布者 ECDSA 签名）并重启。

- Intel / AMD 处理器的 Windows：`MoveDesk-win-x64.exe`
- ARM 处理器的 Windows（如骁龙）：`MoveDesk-win-arm64.exe`
- `manifest.json`：版本、文件大小与 SHA-256、发布者签名

两台电脑要运行同一个版本；单文件、免安装、自带运行库。
程序没有数字签名，Windows 第一次运行会提示，选「更多信息 → 仍要运行」。
源码不公开。
