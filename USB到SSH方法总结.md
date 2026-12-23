# USB 配合热点打通 SSH：8704 实测方法总结

## 1. 先说结论

本车 `10C035878B / H08 / 8704` 已有公钥 SSH 登录 Linux、`uid=0(root)` 和 `/data` 文件双侧摘要一致的历史实车记录。**实际打通的不是纯 USB SSH，而是“车机热点命令入口＋U 盘回收输出＋启动 OpenSSH＋公钥登录”。**

- **热点**：电脑连接车机自己的 SoftAP；TCP 连接必须绑定电脑侧**源端口 7878**。
- **U 盘**：首次用于带入公钥、回收命令输出和确认执行身份；不是插盘自动运行脚本。
- **SSH**：sshd 启动并配置好公钥后，经热点登录，不再需要 U 盘。
- **USB 网卡直连**：已有 ARP／部分 IPv6 连通证据，但有线 22／15500 未打通，不能写成成功方案。
- **冷启动**：公钥和 `/data` 标记跨下电保留已验证；sshd 自动恢复未通过，仍需要重新拉起监听。

本文只整理仓库现存记录，不代表本轮连接、改写或复测了车辆。历史 IP、端口、密钥和设备身份须在下一次获授权操作时重新核对；不外推到其他车型、硬件或版本。

## 2. 成功链路

```text
电脑 WLAN → 车机 SoftAP
  │
  ├─ 本机热点 IPv4:7878 → 车机 IPv4:15500
  │      testiface 0xe3 → /bin/sh -c
  │      ├─ 将 stdout/stderr 写到 FAT32 U 盘，再拔回电脑读取
  │      └─ 配置公钥、准备 /var/run/sshd、拉起 sshd
  │
  └─ SSH 客户端 → 本机 127.0.0.1:2222 字节中继
         → 本机热点 IPv4:7878 → 车机 IPv4:22
         → 公钥认证 → Linux root shell
```

历史成功地址为电脑 `10.173.189.22`、车机 `10.173.189.1`。**7878 是源端口，15500／22 才是目的端口**，不是 `ssh -p 7878`。

## 3. 首次打通的顺序

### 3.1 准备与核对

1. 电脑 WLAN 连接车机自己的热点，不是让车机连接手机热点；确认当前电脑 IPv4、车机 IPv4 及实际路由。
2. 准备 FAT32 U 盘。历史卷标为 `A3OUT`；首次实测操作员所称物理 **USB1 对应 `/tmp/USB/PORT2/PART1`**，不是 PORT1。此映射只代表该次实车记录。
3. 每次输出使用新标记／新文件名，避免将旧回执认成新结果；不要仅凭卷标判断设备身份。
4. 如需首次授权，带入已核对的客户端**公钥**。仓库现有公钥为 `ssh/icas3gp-a3-ed25519.pub`；私钥只留电脑，不复制进 U 盘或文档。
5. 确认源端口 7878 没有被旧中继、SSH 或探测连接占用。首次命令发送阶段不要同时运行 SSH 中继；占用时不回退随机端口。

### 3.2 通过热点命令入口取得可回读结果

使用项目发送器，经电脑热点地址的源端口 7878，向车机 15500 发送短命令。规范工具是 `prepared/network-preflight/testiface_frame.py`，分析工具经 rekit 审查与调度：

```powershell
Set-Location -LiteralPath D:\code\MEB-MKII
.\.venv\Scripts\python.exe tools/rekit/rekit.py describe testiface_frame
```

以下为**整理后的操作模板，不是本轮执行记录**。先核对挂载点确为当前 U 盘、输出文件不存在，再填入当次参数；其中带 `--send` 的命令会在车端执行并写入文件，必须有当次授权。

```powershell
$local = Read-Host '本次电脑热点 IPv4'
$car = Read-Host '本次已核对的车机 IPv4'
$out = Read-Host '本次已确认的 U 盘绝对输出路径，使用新的文件名'
if ($out -notmatch '^/(tmp|mnt)/USB/PORT[0-9]+/PART[0-9]+/[A-Za-z0-9_.-]+$') {
    throw '请核对介质路径；仅允许简单文件名'
}
$nonce = [guid]::NewGuid().ToString('N')
$cmd = "{ echo $nonce; id; } > '$out' 2>&1; sync"
.\.venv\Scripts\python.exe tools/rekit/rekit.py run testiface_frame -- `
    $cmd --host $car --port 15500 --bind-ip $local --bind-port 7878 --send
```

发送后正常回收 U 盘，在电脑读取对应文件，核对新标记和 `id` 输出。历史已读回 `uid=0(root) gid=0(root)`，随后另有 PID／父子进程及 UID 对照记录。

**不能省略的证据边界：**

- 回包 `82 e3 01 01` 是协议 ACK，**不包含 stdout/stderr，也不证明命令成功或 root 身份**。
- 单发 `cat` 不会自动把文件内容变成 TCP 回包；需要显式写盘再回收，或已有终端直接读取。
- 物理 USB1 不应硬编码为 PORT1；此前只写 PORT1 曾导致盘上无回执。
- 使用现有发送器默认布局；不要在命令与校验之间加 NUL。接收端存在 TCP 分段边界问题，单连接单短请求，失败保存证据，不盲目重发。

### 3.3 配置公钥并启动 sshd

历史成功使用 `/home/root/.ssh/authorized_keys`，sshd 配置为 `/etc/ssh/sshd_config_readonly`。公钥文件写入和服务启动仍通过前述已确认的命令入口完成；输出继续定向到 U 盘验证。

下面是**车端命令整理模板**，不是可直接粘贴到 Windows 执行的代码，也不是插盘自执行脚本。先确认介质路径、公钥内容及已有授权文件，保留原有授权，不覆盖其他 key：

```sh
# USB 必须换成本次已确认的挂载点；公钥文件须事先放入盘中。
USB=/tmp/USB/PORT2/PART1
PUB="$USB/icas3gp-a3-ed25519.pub"
# 仅使用已核对的、单行非空 OpenSSH 公钥，不使用私钥。
test -s "$PUB" || exit 1
mkdir -p /home/root/.ssh
chmod 700 /home/root/.ssh
touch /home/root/.ssh/authorized_keys
chmod 600 /home/root/.ssh/authorized_keys
grep -qxF "$(cat "$PUB")" /home/root/.ssh/authorized_keys ||
    cat "$PUB" >> /home/root/.ssh/authorized_keys
mkdir -p /var/run/sshd
chmod 755 /var/run/sshd
sshd -t -f /etc/ssh/sshd_config_readonly &&
    sshd -f /etc/ssh/sshd_config_readonly
```

分成短请求、关联各次回执，不把整段长脚本默认当作一帧发送。已有同一把授权 key 时跳过公钥写入；已有监听时先核对进程，不重复启动。首次追加还需核对原文件尾部换行，避免两条 key 粘连。

启动后应有 22 监听，但最终仍以公钥 SSH 实际登录及命令输出为准。镜像中的 `PermitRootLogin yes` 或 `PermitEmptyPasswords yes` 不等于存在可用口令；本方案使用公钥认证，不依赖猜测密码。

## 4. 日常 SSH：本地中继保持源端口 7878

使用 `tools/a3-link/listen2222.py`。它把本机 `127.0.0.1:2222` 的连接转为从热点地址源端口 7878 到车机 22 的 TCP 连接；不会代替启动车端 sshd。

为遵守本项目解释器和配置边界，下面直接使用项目 `.venv`，**不依赖旧 SSH 别名，也不改全局 SSH 配置**。

终端 A（先结束命令发送阶段的连接）：

```powershell
Set-Location -LiteralPath D:\code\MEB-MKII
$env:A3_LOCAL_IF = Read-Host '本次电脑热点 IPv4'
$car = Read-Host '本次已核对的车机 IPv4'
$env:A3_LINK_BIND = '127.0.0.1'
$env:A3_LINK_PORT = '2222'
$env:A3_SRC_PORT = '7878'
.\.venv\Scripts\python.exe tools/a3-link/listen2222.py $car 22
```

终端 B：

```powershell
Set-Location -LiteralPath D:\code\MEB-MKII
$car = Read-Host '与终端 A 相同的车机 IPv4'
ssh -p 2222 -i .\ssh\icas3gp-a3-ed25519 `
    -o IdentitiesOnly=yes -o HostKeyAlias=$car `
    -o UserKnownHostsFile=D:/code/MEB-MKII/ssh/a3-known-hosts `
    root@127.0.0.1 'id; echo A3SSH-OK'
```

首次出现主机指纹时须通过可信的当前设备记录核对，不能盲目确认。历史 SSH 报告中的 ED25519 主机指纹是 `SHA256:Xl9ArO449d8ElQGJH4u5Em9AB3u7YKU/e0BjIMMdo9I`，仅作历史对照，不代表本轮重新验证。指纹异常时停止，不关闭主机钥校验。

验收输出应包含 `uid=0(root)` 和 `A3SSH-OK`，且确认公钥认证成功。需要交互时去掉最后的远程命令。

**中继限制：**同一时间串行使用一个连接；默认空闲等待约 20 秒，长时间空闲交互会断开。不要同时运行 `relay7878.py`、其他中继或 7878 探测抢端口。不要用让车机回连自身 22 的 OpenSSH `-L` 替代本机字节中继，历史该回连路径受车端 lo 过滤阻断。

仓库另有 `Open-A3Link.ps1`，但其现有实现优先系统 Python，传入 `-CarIp` 会修改用户 SSH 配置，`Status` 也会发起 SSH 探测；因此不作为本文无全局配置变更流程的默认入口。

## 5. 下电后如何恢复

历史冷启动：22 拒绝连接，15500 仍可达；`authorized_keys` 和 `/data` 标记仍在。已记录的一次恢复命令为：

```sh
mkdir -p /var/run/sshd; chmod 755 /var/run/sshd; sshd -t; sshd
```

这是历史实测命令；整理模板建议显式指定前文的 readonly 配置，并用 `&&` 在配置检查成功后才启动。通过已确认的 `0xe3` 入口重拉 sshd 后，再开 SSH 中继，公钥重新登录已验证。此时通常不需要重新写 key 或再插 U 盘。

**这叫“手动恢复”，不叫“开机自动恢复”。** 仓库另有启动挂钩尝试，但没有不经 `0xe3` 的完整冷启动验收。本总结不部署挂钩、不修改只读根、不创建 4445 无认证 shell。

## 6. 常见误判与停止条件

| 现象 | 正确判断／处理 |
|---|---|
| 插入 U 盘没有脚本输出 | 不代表脚本已执行；普通插盘自动执行未成立，先区分触发入口和实际挂载点 |
| USB 网卡改为 `2001:b301` | 只改 USB 身份，不改变芯片；Windows 驱动成功不证明车端匹配或放行 |
| 有 ARP、网卡灯亮或 IPv6 ping 通 | 仅证明对应层次，不证明 22／15500 已开放 |
| 普通 SSH 超时 | 核对热点、路由及真实源端口；不是将目的端口改为 7878 |
| 15500 返回 ACK | 继续核对独立输出；不记为 root 或 SSH 验收 |
| 22 拒绝连接 | 历史冷启动常见于无监听；先核对 sshd，不重复烧写网卡或重写 key |
| 源端口 7878 被占用 | 确认归属后关闭本轮自己的连接；不随机换端口、不批量杀无关进程 |
| SSH 主机指纹变化 | 停止并核实设备身份，不禁用校验 |
| 多次失败且无新证据 | 保留命令、回包、抓包和错误，先定位接口／监听／认证层，不盲目重试 |

## 7. 验收与退出

分别记录：①同次 SSH 公钥认证及 `id`；②撤走 U 盘后仍能执行命令；③`/data` 文件大小与电脑侧 SHA256 一致；④整车下电后不发送 `0xe3`，SSH 是否自动恢复。当前前三类有历史成功证据，第四类未通过，不把不同会话合成一次新验收。

结束时退出 SSH，在终端 A 按 Ctrl+C 停止本轮前台中继；电脑网络如有临时变更，按实际事务恢复。若要撤销公钥或车端配置，先核对本轮增加项和备份，不能直接清空整个 `authorized_keys` 或 `/data/ssh`。本次整理没有执行这些设备操作。

## 8. 仓库证据与配套说明

- [当前项目状态](../../总进度.md)：本车归属与验收边界。
- [A3 汇总](../../scratch/field-a3-20261102-results.md)：完整成功链及冷启动限制。
- [U 盘输出读回](../../scratch/归档/现场与诊断证据/A3-1102-193745--REPORT.md)：USB1 实际 PORT2、nonce 和 `id`。
- [身份与进程对照](../../scratch/归档/现场与诊断证据/A3-1102-194321--REPORT.md)：派生进程树 UID 0，不冒充 testiface 主进程身份。
- [SSH 公钥登录](../../scratch/归档/现场与诊断证据/A3-1102-201656--REPORT.md)：`A3SSH-OK`、指纹、`/data` 双侧摘要。
- [冷启动与手动恢复](../../scratch/归档/现场与诊断证据/A3-1102-203500--REPORT.md)：key 保留但 sshd 不自起。
- [接入与现场验证](../../references/research/8704-接入与现场验证.md)：有线、热点、USB 及服务边界。
- [Windows 现场流程](../network-preflight/WINDOWS-FIELD-SOP.md)：接口快照、探测、采集和配置恢复。
- [发送器源码](../network-preflight/testiface_frame.py)；[中继源码](../../tools/a3-link/listen2222.py)。
- [CM648 ID 与驱动说明](../usb-ethernet-id-driver-switch/README.md)：独立网卡操作，不是 SSH 成功的前置必做项。
