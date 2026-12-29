EasyMesh beta 0.7 — 小于 25 MB 的分卷包

请下载全部 3 个 .zip.001 / .zip.002 / .zip.003 文件，放在同一个文件夹。
每个分卷最多 24,000,000 字节，低于 25,000,000 字节。
这些是同一个完整 ZIP 的连续分卷，不是可独立解压的 ZIP。请保留文件名。

Windows 合并（PowerShell）：
在分卷所在文件夹打开 PowerShell，执行以下一整行命令：

cmd /d /c 'copy /b EasyMesh-Windows-beta-0.7.zip.001+EasyMesh-Windows-beta-0.7.zip.002+EasyMesh-Windows-beta-0.7.zip.003 EasyMesh-Windows-beta-0.7.zip'

合并后用 Windows 自带解压功能解压 EasyMesh-Windows-beta-0.7.zip。
也可用支持分卷的 7-Zip 从 .001 开始打开并解压。

可选：校验合并后的 ZIP：
Get-FileHash .\EasyMesh-Windows-beta-0.7.zip -Algorithm SHA256

预期 SHA256：
22ea14ec98acc4e71e24b02fd8bd22f2b44d63088496a507141b12f4a3017079

解压进入 EasyMesh-Windows-beta-0.7 目录，在已按 requirements-build.txt
安装好构建依赖的 Windows x64 Python 环境中，执行完整命令：

python -m PyInstaller --clean --noconfirm EasyMesh.spec

成品是 dist\EasyMesh，整个目录一起分发。
保留 EasyMesh.exe、EasyMesh-worker.exe 和 _internal，无需安装或启动批处理。
requirements.txt 是运行依赖；requirements-build.txt 包含 PyInstaller。

本包包含已验证的 examples/FCBGA no mesh 纯配方快照：全部 6 个文件、3 个模板和 10,000 个 Bump（无网格）。
复制整个示例文件夹到可写位置，打开 FCBGA no mesh.easymesh.json，
按单 Bump → Connected Bumps → Package → 导出 CDB 的顺序生成结果。
向 EXE 使用者分享时，请一并提供整个示例文件夹。

SHA256SUMS.txt 记录每个分卷及本说明的校验值。
合并字节一致性、ZIP CRC、内部文件校验及源码/wheel运行检查已在 macOS 验证。
Windows EXE 需由你在 Windows 构建；本次未在 Windows 实机验收。
