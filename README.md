# Debian 12 / 13 VPS 运维管理脚本 (`debian.sh`)

![OS](https://img.shields.io/badge/OS-Debian%2012%20%7C%2013%20(Bookworm%20%2F%20Trixie)-A81D33?logo=debian&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Pure%20Bash-4EAA25?logo=gnu-bash&logoColor=white)
![Version](https://img.shields.io/badge/Version-v1.8.1-1f6feb)

专为 **Debian 12 (Bookworm) / Debian 13 (Trixie)** 打造的无侵入、纯 Shell 运维聚合脚本。内置增量依赖检查与 `dpkg / grub-pc` 异常自检修复、SSH 防失联安全加固、白名单管理与登录日志巡检、常用网络测速与体检集成、WireGuard 多末节 / `nftables` 独立分表转发向导，以及全引导式 `tcpdump` 抓包工具。所有第三方脚本均在独立子进程中运行，不劫持、不覆盖原厂快捷指令。

> [!WARNING]
> **系统适配声明**：本脚本**仅适配 Debian 12 (Bookworm) 与 Debian 13 (Trixie)**，请勿在 CentOS、Ubuntu、Alpine 等其他 Linux 发行版上运行。

---

## 快速开始（Debian 12 / 13 VPS 一键运行）

以 `root` 用户登录 VPS 后执行以下命令即可运行，首次运行会自动注册系统快捷指令 `/usr/local/bin/debian`：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/365uncle/debian/main/debian.sh)
```

> 若极简系统提示 `curl: command not found`，先执行 `apt-get update && apt-get install -y curl` 后再运行上方命令即可。

后续在终端直接输入以下命令即可随时呼出管理菜单（旧版快捷指令 `debian12` 会在更新或重新注册时自动迁移清理）：

```bash
debian
```

> [!NOTE]
> **老版本迁移提示**：本仓库已由 `365uncle/debian12menu`（`debian12menu.sh`）迁移更名为 `365uncle/debian`（`debian.sh`）。此前已安装旧版本的用户，请重新执行一次上方一键启动命令以自动覆盖更新 `/usr/local/bin/debian`（无需手动卸载，后续即可继续使用菜单 `9. 更新本菜单脚本到最新版`）。

> 本地 Windows（Git Bash）或 macOS 环境下可直接执行 `bash debian.sh`（自动进入纯菜单 UI 预览模式，不会修改本机系统）。

---

## 完整功能菜单结构

```text
Debian 12/13 VPS 运维管理菜单
├── 1. 检测类
│   ├── 1. IP质量、解锁
│   │   ├── 1. IP质量体检脚本(IPv4、IPv6)       # Check.Place 双栈质量与解锁体检
│   │   └── 2. iplense 检测 (IPv4)               # iplense 中文 IPv4 画像检测
│   ├── 2. 融合怪测试                             # ECS 综合性能与线路测评（执行后自动清理）
│   ├── 3. NQ 测试                               # NodeQuality 节点质量测试
│   ├── 4. TQ 测试                               # TcpQuality TCP 链路质量测试
│   └── 5. 指定区域测速（默认北京）                # 三网指定区域带宽测速
│
├── 2. 配置类
│   ├── 1. 修改系统名称                           # hostnamectl 永久生效 + 自动同步与备份 /etc/hosts
│   ├── 2. 安装常用依赖                           # 12 项基础工具增量检测安装，内置 dpkg/grub-pc 异常自检修复
│   ├── 3. SSH相关
│   │   ├── 1. 修改 SSH 端口                      # 双开端口 + 新端口验证 + 异常/取消自动回滚防失联
│   │   ├── 2. 修改 SSH 登陆方式（密码/密钥）      # 写入高优先级 00-auth-mode.conf 标准化参数 + 防失联自动回退
│   │   ├── 3. 配置SSH白名单                      # 独立 99-whitelist.conf (Match all 守卫) + 一键 WG/当前 IP + 防失联回滚
│   │   ├── 4. 查看 SSH配置                       # 实时展示监听端口、带中文注释的认证参数及白名单/Include 状态
│   │   └── 5. 查看 SSH 登录日志                  # 最近 20 条成功记录，7 列动态对齐 + 公钥指纹 + 白名单 CIDR/备注关联
│   ├── 4. 设定定时重启                           # 支持每日 / 每周 / 每月，自动校验北京时间
│   └── 5. 修改系统时区（CST, +8）                # 切换 Asia/Shanghai 并联动重载 cron
│
├── 3. 系统类
│   ├── 1. Debian 漏洞修补与系统升级               # 安全更新、系统升级、grub-pc 异常修复与未就绪重启拦截
│   └── 2. 安装并配置 nftables 端口转发            # 独立分表 table inet hy2_nat，支持 UDP 端口跳跃持久化
│
├── 4. 常用软件类
│   ├── 1. Realm 转发                             # 独立调用，完整保留原厂 pf 快捷指令
│   ├── 2. Sing-box                               # 独立调用，完整保留原厂 singbox 快捷指令
│   ├── 3. 3x-ui 安装                             # 独立安装 v3.10.2，完整保留原厂 x-ui 快捷指令
│   ├── 4. 3x-ui 修改监听 IP                      # 一键修改面板监听地址
│   ├── 5. IP 净化 - 中枢                         # IP-Sentinel 中枢端部署
│   ├── 6. IP 净化 - 节点                         # IP-Sentinel 节点端部署
│   └── 7. WireGuard 隧道配置助手
│       ├── 1. 安装 WireGuard                     # 安装 wireguard 与 wireguard-tools
│       ├── 2. 生成一对新的公钥/私钥               # 快速生成并带中文标签展示密钥对
│       ├── 3. 交互式一键配置/更新                 # 末节单 Peer / 中心多末节 / 手动增删 Peer，描述优先+智能网段推导
│       ├── 4. 启动 / 重载 / 设开机自启            # 支持 wg syncconf 无中断热重载与开机自启
│       ├── 5. 查看 WG配置(nano /etc/wireguard/wg0.conf)  # 编辑前快照备份 + 退出自动 wg-quick strip 语法校验
│       └── 6. 配置 nftables NAT 伪装 (客户端经中心节点可访问公网)  # 独立 table inet wg_nat 双向开关，零干扰其他规则
│
├── 5. 快捷检查类
│   ├── 1. tcpdump抓包                            # 自动检测安装 tcpdump，执行前预览命令，Ctrl+C 仅停抓包不退脚本
│   │   ├── 1. 按端口抓包                         # 单/多端口 + 双向/源/目的方向
│   │   ├── 2. 按协议抓包                         # TCP / UDP / ICMP / 自定义协议
│   │   ├── 3. 按源目地址抓包                     # IPv4/IPv6/CIDR + 双向/源/目的方向
│   │   └── 4. 组合条件抓包                       # 协议 + 地址 + 端口自由组合，回车或空格跳过为 any
│   └── 2. 查看 SSH 登录日志                      # 与 2.3.5 共用，7 列对齐展示最近 20 条登录成功记录与白名单命中状态
│
├── 9. 更新本菜单脚本到最新版                      # 校验脚本头与 bash -n，防降级覆盖并 exec 无缝重启
└── 0. 退出脚本
```

### 核心设计亮点
- **防失联安全机制与日志巡检**：SSH 端口修改、高优先级认证模式（`00-auth-mode.conf`）与独立白名单（`99-whitelist.conf` + `Match all` 守卫）均内置 `sshd -t` 预检、平滑重载、新窗口实测确认与 `INT/TERM/HUP` 断线自动回滚；配套 SSH 登录日志巡检支持 7 列动态对齐、实时监听端口关联、公钥指纹末 8 位提取及白名单 CIDR/备注高亮匹配。
- **dpkg / grub-pc 自检与修复**：针对云厂商 KVM 镜像常见的 `grub-pc` 启动盘残留问题，内置自动反推真实系统整盘 + 一键修正/原生交互修复向导，防止 `apt-get` 及第三方安装脚本静默卡死，并在系统升级后拦截未修好 GRUB 时的危险重启。
- **独立分表隔离**：`nftables` 端口转发（`table inet hy2_nat`）与 WireGuard NAT 伪装（`table inet wg_nat`）分别写入 `/etc/nftables.d/` 独立文件并精准操作各自表，绝不执行全量 `flush ruleset` 误伤其他业务规则。
- **WireGuard 结构化管理**：统一「描述优先」动态提示、末节自动推导 `/24` 网段、中心支持多末节循环录入与无损增删指定 Peer、自动滚动保留最近 5 份 `.bak` 备份、原子写回并自动同步 `wg0.conf` 底部 NAT 状态注释块。
- **远程脚本安全沙箱**：所有第三方脚本统一经临时文件下载、`bash -n` 语法预检、独立子 Shell 执行并在结束后自动清理。

---

## 致谢与引用声明

本脚本在【检测类】与【常用软件类】中集成了多位开源社区作者的优秀脚本（均通过官方 Raw/发布地址实时拉取并在独立子进程中执行），在此向所有上游项目及作者表示诚挚感谢：

| 菜单功能 | 项目名称 | 作者 / 团队 | 项目主页 / 源码地址 |
| :--- | :--- | :--- | :--- |
| `1.1.1` IP质量体检脚本(IPv4、IPv6) | IPQuality (Check.Place) | xykt | https://github.com/xykt/IPQuality |
| `1.1.2` iplense 检测 (IPv4) | IPLense | iplense.cc | https://iplense.cc |
| `1.2` 融合怪测试 | ECS (融合怪测评脚本) | spiritLHLS | https://github.com/spiritLHLS/ecs |
| `1.3` NQ 测试 | NodeQuality | LloydAsp | https://github.com/LloydAsp/NodeQuality |
| `1.4` TQ 测试 | TcpQuality | ibsgss | https://github.com/ibsgss/TcpQuality |
| `1.5` 指定区域测速（默认北京） | 区域三网测速脚本 | yolo2.cc | https://sq.yolo2.cc |
| `4.1` Realm 转发 | realm-xwPF | zywe03 | https://github.com/zywe03/realm-xwPF |
| `4.2` Sing-box | sing-box 一键脚本 | SpeedupMaster | https://github.com/SpeedupMaster/sing-box |
| `4.3` 3x-ui 安装 | 3x-ui | MHSanaei | https://github.com/MHSanaei/3x-ui |
| `4.5` / `4.6` IP 净化（中枢 / 节点） | IP-Sentinel | hotyue | https://github.com/hotyue/IP-Sentinel |

---

## 免责声明

本脚本仅用于 Debian 12 / 13 服务器日常运维学习与网络环境测试。由于脚本涉及 SSH 端口与登录认证方式修改、系统升级、`nftables` 防火墙规则及 WireGuard 路由配置等高权限系统操作，**请务必先在测试环境验证并做好数据与配置备份后再用于生产环境**。因使用或修改本脚本所产生的任何直接或间接风险与损失，均由使用者自行承担；涉及第三方开源脚本的部分，其行为与许可协议归各自原作者所有。

---

## 更多文档

- [查看完整迭代与开发记录 (CHANGELOG.md)](./CHANGELOG.md)
- [查看详细菜单交互逻辑树 (LOGIC_TREE.md)](./LOGIC_TREE.md)
