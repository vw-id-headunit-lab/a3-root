# 车机应用商店「更新交换」安装任意 APK 的方法

> 整理日期：2026-12-23。工作目录：`D:\code\MEB-MKII\vendor\artex\artex-0.3.39-windows-amd64\data\sessions\conv-17`
> 状态：**端到端已验证**，qqlive、SimpleSSHD（含注入代码版本）、TermOne Plus 均通过此方法成功安装。

## 1. 拓扑与关键资产

| 组件 | 地址 / 位置 |
|---|---|
| A3 Linux guest（root） | `ssh vw-a3`（hostname 10.173.189.1） |
| Android VM（VM4） | `192.168.0.99` / `fd53:7cb8:383:3::99` |
| A3 IPv6 | `fd53:7cb8:383:3::108` |
| 商店 API（VM 内白名单域名） | `hu-api-ngi.mos.csvw.com`（更新检查 `search-newest-version`、公钥 `search-public-key`） |
| MITM 代理 | A3 `/tmp/mitm_proxy.py`，监听 `*:8888` |
| NAT 规则 | `ip6tables PREROUTING -s fd53::99 --dport 50006/50007 → REDIRECT 8888`（IPv4 192.168.0.99 同理） |
| 工件缓存 | `/nav/cache_f430f606f5cd4a24.apk`（+ `.total` 记录大小），命中后毫秒级供给 |
| RSA 公钥缓存 | A3 `/nav/pubkey_cache.bin`，PC `pubkey_cache.bin` |

**持久性**：`/nav` 跨重启保留；`/tmp`、NAT/路由规则、代理进程重启即失。**Android VM 每次车机重启清空新装应用**，恢复后必须重新走一遍商店安装。

## 2. 商店工件密码学（已完全破解）

1. `search-public-key` 返回 RSA-1024 公钥（缓存于 `/nav/pubkey_cache.bin`）。
2. 更新条目里的 `encryptAes` 是 128 字节 RSA 块。**用公钥直接解密**：`m = c^e mod n`（e=65537），再做 PKCS#1 v1.5 type 1 解填充，得到 JSON：
   ```json
   {"mode":"AES-CBC","iv":"X20QBu3WlfI76rij","aes":"5lg90gg729aaYsTw"}
   ```
   （工具：`rsa_unwrap.py`）
3. **APK 工件 = AES-128-CBC + PKCS7**，key/iv 就是上面 16 字节 ASCII。已验证 qqlive 密文解密后为 `PK\x03\x04`，且自有 APK 加密 roundtrip 成功。
4. 条目字段对应关系：
   - `encryptApkHash` = **密文** 的 SHA-256（hex）
   - `softwareSize` = **密文** 字节数
   - `downloadUrl` = 工件 URL（代理按 URL 映射到本地缓存）
   - `encryptAes` = **原样复用 qqlive 的字段即可**（同一 key/iv，无需重新 RSA）

## 3. 伪造安装流程（任意 APK）

前提：APK 已签名（apktool 重打包后用 `uber-signer.jar` 签 debug 证书即可，商店不校验签名者）。

1. 加密：
   ```python
   enc = AES.new(b"5lg90gg729aaYsTw", AES.MODE_CBC, b"X20QBu3WlfI76rij").encrypt(apk + pkcs7pad)
   ```
2. 修改 `mitm_proxy_v60.py`：
   - `SWAP_HASH = sha256(enc)`、`SWAP_SIZE = len(enc)`
   - `o["versionCode"] = "<递增>"`、`o["versionName"] = "<递增>"`（必须递增，商店才提示更新）
3. 推送：`scp` 密文到 A3 `/nav/<name>_enc.apk`，`mitm_proxy_v60.py` 到 `/tmp/mitm_proxy.py`。
4. 播种缓存：
   ```python
   os.remove("/nav/cache_f430f606f5cd4a24.apk")
   os.link("/nav/<name>_enc.apk", "/nav/cache_f430f606f5cd4a24.apk")
   open("/nav/cache_f430f606f5cd4a24.total","w").write(str(len(enc)))
   ```
5. 重启代理（`pkill -f mitm_proxy` 后 `start_new_session` 拉起）。
6. 车机商店点「更新」→ 代理把更新条目替换为伪造工件 → 下载命中缓存 → 解密安装成功。

**一键脚本**（PC 工作目录）：
```bat
java -jar apktool.jar b sshd_src -o out_unsigned.apk
java -jar uber-signer.jar -a out_unsigned.apk
python forge_deploy.py out_unsigned-aligned-debugSigned.apk <name>_enc.apk <versionCode> <versionName>
```
`forge_deploy.py` 自动完成 1–5 步。

**车机重启后恢复**：
```bat
python redeploy_full.py
```
恢复 direct-internet 路由、NAT/INPUT 规则、代理与监听器。**不要**再把 50005（rsi-gateway）NAT 走，否则全部 Android 应用无法载入。恢复后需把缓存重新 link 到最新 `_enc.apk`（redeploy 只校验大小，不自动换版本）。

## 4. 代理行为要点

- `swap_update`：对所有匹配更新条目设 `isForceUpdate=1`、替换 URL/Hash/Size、复用 qqlive `encryptAes`。
- 下载 URL 命中 `/nav/cache_f430f606f5cd4a24.apk` 直接供给。
- 另有「静默连接桥接」：新连接 12 秒无数据则桥到 `::1:4444`（rs_server），用于尝试 reverse shell（目前未通）。
- 日志：A3 `/tmp/mitm.log`（REQ/DUMP/UPDATE-SWAP）、`/tmp/mitm.err`。

## 5. 已验证的边界（别再重复踩坑）

- 52MB 工件报存储不足；13.5MB qqlive、3.2MB SimpleSSHD、5.7MB TermOne 可装。
- **VM 第三方应用按 UID 完全断网**（入站/出站，含 PC 直连与白名单域名）；系统应用（商店）网络正常。SimpleSSHD 2222、nc/Java Socket 外连均不通。
- TermOne Plus 安装后不在应用网格；`appEntryPoints` 仅 26 个系统/预装应用。
- **IVI 加载器对 onCreate 有时限**：注入代码若同步执行慢命令会「加载失败」；必须后台线程执行。
- **UI 弹窗读回通道可用**：注入 `Rshell.run(Activity)` 后台执行 shell 命令，`AlertDialog` 显示输出，用户拍照 OCR 读回（rapidocr-onnxruntime）。
- VM 完整分区备份：`D:\code\MEB-MKII\scratch\vm4-backup-20261219T095125Z`（super.img 已用 Python LP 解析器 `super_list.py` 解出 system_a/vendor_a，ext4 库直接读文件）。
- **VM 无 adbd 二进制**（/system/bin、vendor 均无），`init.svc.adbd=stopped`，Android 11 user 版；`persist.adb.tcp.port=5555` 已配置。
- 系统服务 `cns_hmi_service` 支持 `cmd` 命令：`executeAppType`、`switchtolinux`、`switchcanvas` 等（AppManager.apk 内 DebugHelper）。

## 6. 当前进度（adb 目标）

- 最新注入工件：v10.0.27（`sshd_rs21_enc.apk`）：后台线程执行 `cmd cns_hmi_service` 等诊断，异常也弹窗。
- 待确认 `cmd` 系统服务通道是否对第三方 uid 开放，以争取系统身份执行，最终恢复 adbd。
