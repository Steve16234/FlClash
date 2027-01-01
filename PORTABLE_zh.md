# FlClash Windows 强制便携版源码

基于上游 7fe521a，已包含 concord 和 prism_ui 源码。请在 Windows 按 README_zh_CN.md 的“从源码构建”准备工具，跳过克隆步骤，在项目根目录执行：

    flutter pub get
    dart run tool/package.dart windows

使用 dist 下的 ZIP，解压到可写目录，例如 D:\FlClash。启动后检查程序旁的 portable\user（配置、订阅和数据库）和 portable\cache（缓存）。即使启动前没有 portable 目录也会自动创建，无法写入时会报错。避免使用指向其他磁盘的目录链接。

首次启动可能复制当前账号旧数据，原件保留。退出后整体移动目录，重启确认设置仍在。升级请保留 portable 并继续使用本修改版。请妥善保护含密码和订阅的目录。系统代理、开机启动和 TUN 服务仍由 Windows 管理。
