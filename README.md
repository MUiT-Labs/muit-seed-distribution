# MUiT Seed Cell · RC4F / 10

Offline Linux x86-64 experimental pre-release. Debian 13, loopback only, local CLI. The standalone L0 core includes Observer and SQLCipher. No model, model runtime, private source, accounts, database, telemetry upload or automatic update is supplied. Use an empty isolated guest and synthetic data only. No production support.

[下载 Linux x86-64 预发行版](https://github.com/MUiT-Labs/muit-seed-distribution/releases/tag/v0.1.0-rc4f.10) · 签名截止 2027-03-25 20:12:51 UTC

    059124e76b4b8cbe76e06c0a16e8250c7c8a37a62cb58cd55ccece09be51cb6a  muit-seed-cell-rc4f-10-linux-amd64.tar.gz

## C09G 离线安装注意事项

本轮继续使用同一 RC4F.10 签名安装包。L0 默认，安装包无变更。实验宿主的固件启动顺序还原校验未通过，实验控制器不随公开包分发。仅在空白隔离来宾中安装，保留原启动配置，核对恢复结果后再启用原系统。

## C09F 安装兼容性

C09F 离线实验沿用上述 RC4F.10 签名安装包，已在 Debian 13 x86-64、1 核、1 GiB 内存、8 GiB 空盘、无网卡的来宾中核验安装。此规格为短测条件，不代表最低配置。已有 RC4F.10 无需为本次实验重装。默认 L0 不变，公开包不包含 Qwen、实验适配器或盲测数据。

## 安装与验证

在可信设备下载发布附件 muit-seed-cell-rc4f-10-linux-amd64.tar.gz，按发布说明核对外层 SHA256。传入无网卡的独立 Debian 13 amd64 实验来宾。在本地管理员控制的空目录解压，核实安装脚本及可信指纹后执行下列命令。安装器不覆盖现有目标，不自启、不改网络。系统需提供 useradd、coreutils 和标准 shell。

    tar -xzf muit-seed-cell-rc4f-10-linux-amd64.tar.gz
    cd install
    sha256sum -c SHA256SUMS
    sh install.sh
    cd /opt/muit-seed-cell-rc4f
    ./seed-cell-linux-amd64 help
    ./seed-cell-linux-amd64 check

实验签名公钥 SHA256 为 624b36dee5f154757b9ccc249bfc59ae005a2307ab610ff01bb79c91975bf4b7。请从独立可信渠道核实公钥及校验器。签名覆盖版本 10、核心摘要与截止时间。安装时验证签名和时效并执行临时目录回退自测。签名到期后需新发行包，禁止改系统时钟。安装脚本及文档由外包摘要校验。

## 离线实验

首次使用由本机管理员执行 ./seed-cell-linux-amd64 init，创建 seedcell 与 seednotes 两个专用系统账户。仅输入一个主口令并盲输确认。允许 8–256 个 ASCII 可打印非空格字符（大小写、数字及标点均可，无强制组合）。建议使用更长的随机口令。勿将口令放入命令行。后续受保护命令使用同一个主口令。旧四凭据部署仍需原凭据，本版不自动迁移或覆盖。新建实验节点请使用空来宾。

主口令解封管理账户专属目录中的 vault.keys。四个随机凭据分别用于库解锁、管理员登录、恢复与成员身份。掌握主口令及凭据包即有机会取得四者，不能将此设计视为多因素认证。凭据包与数据库一起泄露时，较短的口令风险较高。

在安装目录使用 ./seed-cell-linux-amd64 加以下子命令。

- rotate-unlock、rotate-admin、rotate-recovery、rotate-member 分别废止并随机替换当前槽。成员轮换同时关闭写授权。轮换中断时用相同命令及原主口令重试。轮换不擦除历史备份、外部副本或泄露的库密钥。
- recovery-export 显式导出恢复码至 root 专用的 /run/seed-cell-recovery，仅允许 tmpfs、拒绝覆盖。请立即转移到独立离线保管介质并移除临时副本。切勿与备份同放或上传。恢复槽轮换后重新导出。遗失主口令和恢复材料将无法恢复。
- 完整备份沿用 RC4 已受保护的实验域及独立外部锚。full-backup 后同时保存 cell.full、cell.full.kit 与独立可信的封包摘要。kit 由恢复码加密，包含恢复时验证原管理员、成员所需的材料。无须提供原主口令。空来宾 prepare 后按原协议置入两文件及可信外部锚，full-restore 输入原恢复码并两次输入新主口令。另存新锚并核对 full-check，重新导出新恢复码。仅做观测历史备份时同时保留 export 目录和 export.auto 标记。请勿使用真实账户或真实数据。

    ./seed-cell-linux-amd64 status
    ./seed-cell-linux-amd64 demo-confirm

第二条命令仅供明确授权的一次性合成随手记验证。默认 L0，未提供自然语言自动执行。请勿把观测历史导出当作完整备份。完整恢复及防回滚要求独立的可信外部记录和受控启动，不在本公开安装指南的验收范围内。禁用真实业务、公开服务及生产部署。

## 卸载和回退

停止前台任务，确认没有相关进程或挂载。仅将 /opt/muit-seed-cell-rc4f 移到管理员控制的隔离备份目录即可停用，确认无依赖后再按本地规程移除。保留专用账户和 /var/lib/seed-cell、/var/lib/cell-notes。安装前保留旧版本及其独立数据副本。不得用旧程序打开新版库或以回退恢复旧授权。

Third-party terms are in NOTICES.txt. GitHub automatically generated source archives of the public distribution repository contain installation materials only. Use the named binary asset.

