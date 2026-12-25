# MUiT Seed Cell · RC4F / 09

Offline Linux x86-64 experimental pre-release. Debian 13, loopback only, local CLI. The standalone L0 core includes Observer and SQLCipher. No model, model runtime, private source, accounts, database, telemetry upload or automatic update is supplied. Use an empty isolated guest and synthetic data only. No production support.

[下载 Linux x86-64 预发行版](https://github.com/MUiT-Labs/muit-seed-distribution/releases/tag/v0.1.0-rc4f.9) · 签名截止 2027-03-25 19:02:08 UTC

    403ca15db856a2f07ac136e7ae1bcd7cb54ea634ea00b7dbb5fac1f4353f365d  muit-seed-cell-rc4f-09-linux-amd64.tar.gz

## 安装与验证

在可信设备下载发布附件 muit-seed-cell-rc4f-09-linux-amd64.tar.gz，按发布说明核对外层 SHA256。传入无网卡的独立 Debian 13 amd64 实验来宾。在本地管理员控制的空目录解压，核实安装脚本及可信指纹后执行下列命令。安装器不覆盖现有目标，不自启、不改网络。系统需提供 useradd、coreutils 和标准 shell。

    tar -xzf muit-seed-cell-rc4f-09-linux-amd64.tar.gz
    cd install
    sha256sum -c SHA256SUMS
    sh install.sh
    cd /opt/muit-seed-cell-rc4f
    ./seed-cell-linux-amd64 help
    ./seed-cell-linux-amd64 check

实验签名公钥 SHA256 为 dd835f5fe295081dca0ed122ded15f930c31f744fa321f00de9de56c15a715c9。请从独立可信渠道核实公钥及校验器。签名覆盖版本 09、核心摘要与截止时间。安装时验证签名和时效并执行临时目录回退自测。签名到期后需新发行包，禁止改系统时钟。安装脚本及文档由外包摘要校验。

## 离线实验

首次使用由本机管理员执行 ./seed-cell-linux-amd64 init，创建 seedcell 与 seednotes 两个专用系统账户。分别设置解锁口令、管理员口令、恢复口令及高熵成员凭据，独立离线保管。请勿使用真实账户或真实数据。

    ./seed-cell-linux-amd64 status
    ./seed-cell-linux-amd64 demo-confirm

第二条命令仅供明确授权的一次性合成随手记验证。默认 L0，未提供自然语言自动执行。请勿把观测历史导出当作完整备份。完整恢复及防回滚要求独立的可信外部记录和受控启动，不在本公开安装指南的验收范围内。禁用真实业务、公开服务及生产部署。

## 卸载和回退

停止前台任务，确认没有相关进程或挂载。仅将 /opt/muit-seed-cell-rc4f 移到管理员控制的隔离备份目录即可停用，确认无依赖后再按本地规程移除。保留专用账户和 /var/lib/seed-cell、/var/lib/cell-notes。安装前保留旧版本及其独立数据副本。不得用旧程序打开新版库或以回退恢复旧授权。

Third-party terms are in NOTICES.txt. GitHub automatically generated source archives of the public distribution repository contain installation materials only. Use the named binary asset.

