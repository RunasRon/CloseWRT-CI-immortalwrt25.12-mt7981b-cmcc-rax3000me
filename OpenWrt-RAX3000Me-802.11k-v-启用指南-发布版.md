# OpenWrt RAX3000Me 启用 802.11k/v：方案与验证记录（注释版）

> 日期：2026-12-14
> 设备：CMCC RAX3000Me（MT7981 / Filogic 820，Wi-Fi 6，2.4G `ra0` + 5G `rax0`）
> 固件：ImmortalWrt 25.12-SNAPSHOT r0-974dbf4（内核 6.12.118，无线驱动 **mt_wifi 7.6.7.3 闭源**）
>
> 发布说明：已隐去 MAC / SSID / IP 等标识信息。文中 `<CLIENT_MAC>`、`<BSSID_5G>`、
> `<SSID_5G>` 等尖括号占位符请替换为自己环境的实际值。

> 备注：这份文档记录的是闭源无线驱动下改 DAT 配置文件的实操过程，不是 LuCI 界面教程。DAT 指 `/etc/wireless/mediatek/*.dat`，是闭源 mt_wifi 驱动在模块加载时读取的配置文件，因此 LuCI 里看不到 11k/v 开关并不奇怪。不同设备、固件和驱动版本的行号、键名可能不同，文中的 `<CLIENT_MAC>`、`<BSSID_5G>`、`<SSID_5G>` 必须替换成自己环境的实际值，不能直接照抄。
>
> 复检更新（2026-12-25）：设备已保留配置升级至 chasey-dev 26.12.21（r0-6b6cb49），DAT 改动保留并复核通过；新固件默认配置已原生包含 11v，手动改动变为冗余但无害。详见 §7。

---

## 第一部分：完整方案（可直接照做）

### 1. 结论速览

| 协议 | 状态 | 说明 |
|---|---|---|
| 802.11n | ✅ 一直支持 | 芯片向下兼容，无需操作 |
| **802.11k**（RRM） | ✅ 启用 + 功能验证通过 | DAT 原有 `RRMEnable=1` |
| **802.11v**（BSS TM） | ✅ 启用 + 功能验证通过¹ | **本次改动：DAT 新增 `WNMEnable=1`** |
| 802.11r（FT） | ❌ 未启用 | 单 AP 无必要；多 AP 时可试 iwpriv 键 `ftenable`/`ftmdid` 等（见 §5.6） |

> ¹ "功能验证通过"的边界：**协议往返级别**——观察到 BTM Request 发出且客户端回包被驱动
> 处理。Response 状态码（accept/reject）未记录，客户端实际切换行为未验证；往返在 5G
> （Intel BE200 客户端）观察到，2.4G 仅确认发送路径、响应未观察到。详见 §3.3 与 §5.5 第 4/5 条。

**核心原理一句话**：闭源 mt_wifi 驱动的 11k/v 开关不在 LuCI，而在
`/etc/wireless/mediatek/*.dat` 配置文件里；改完必须 **reboot**（DAT 只在驱动模块加载时读取）。

> 备注：11n 是芯片本身向下兼容的能力，这次没有做任何操作。11k 在 DAT 里原本就有 `RRMEnable=1`，所以没有新增开关，只做了验证。11v 原来没有对应配置，这次在 DAT 中补了 `WNMEnable=1`，重启后观察到 BTM Request 能发出、客户端回包也能被驱动处理，因此记为“功能验证通过”。但这个“通过”只到协议往返这一层，回包状态码没有记录，客户端是否真的执行切换也没有验证；完整往返只在 5G 的 Intel BE200 上看到，2.4G 只确认了发送路径。11r 没有启用，因为当前是单 AP，没有快速漫游的必要；多 AP 时再去试 iwpriv 的 `ftenable`、`ftmdid` 等键。

### 2. 启用步骤（11v 为例；11k 原本已启用，步骤相同只是键已存在）

```sh
# 1) 改前检查：确认 RRMEnable 是否有多行、WNMEnable 是否已存在
#    （若 DAT 为多 section 结构，sed /a 会在每个 RRMEnable 行后各插一条，需先确认）
grep -n "^RRMEnable=\|^WNMEnable=" /etc/wireless/mediatek/mt7981.dbdc.b*.dat
#    实测参考：两个文件均为扁平单 section，各只有 1 条 RRMEnable=，无 WNMEnable → 可安全插入

# 2) 备份（/root 不在 sysupgrade 保留列表，需长期留存请另存）
cp /etc/wireless/mediatek/mt7981.dbdc.b0.dat /root/mt7981.dbdc.b0.dat.bak
cp /etc/wireless/mediatek/mt7981.dbdc.b1.dat /root/mt7981.dbdc.b1.dat.bak

# 3) 在 RRMEnable=1 行后追加 WNMEnable=1（grep -q 防重复执行时二次插入）
for f in mt7981.dbdc.b0.dat mt7981.dbdc.b1.dat; do
  grep -q "^WNMEnable=" /etc/wireless/mediatek/$f || \
  sed -i "/^RRMEnable=/a WNMEnable=1" /etc/wireless/mediatek/$f
done

# 4) 改后复查：RRMEnable / WNMEnable 各应只出现一次
grep -n "RRMEnable\|WNMEnable" /etc/wireless/mediatek/mt7981.dbdc.b*.dat
#    预期（行号以实际固件为准）：
#    mt7981.dbdc.b0.dat:302:RRMEnable=1
#    mt7981.dbdc.b0.dat:303:WNMEnable=1
#    mt7981.dbdc.b1.dat:304:RRMEnable=1
#    mt7981.dbdc.b1.dat:305:WNMEnable=1

# 5) 生效：必须整机重启（wifi reload 不重读 DAT）
reboot
```

**回滚**（恢复备份 + 重启即可）：

```sh
cp /root/mt7981.dbdc.b0.dat.bak /etc/wireless/mediatek/mt7981.dbdc.b0.dat
cp /root/mt7981.dbdc.b1.dat.bak /etc/wireless/mediatek/mt7981.dbdc.b1.dat
reboot
```

> 备注：闭源 mt_wifi 驱动的 11k/v 开关不在 LuCI 里，而在 `/etc/wireless/mediatek/*.dat`，并且驱动只在模块加载时读这些文件，所以改完后 `wifi reload` 不会生效，必须整机重启。改之前要先 `grep` 确认 `RRMEnable` 是否只有一条：如果 DAT 是多 section 结构，`sed /a` 会在每个匹配行后各插一条，结果就不对了。确认结构后再备份两个 DAT 文件，用 `grep -q` 防止重复执行时二次插入，追加 `WNMEnable=1`，改完复查两个键各只出现一次，最后 `reboot`。要回滚就把备份拷回去再重启。

### 3. 验证方法（三级，由浅入深）

#### 3.1 驱动运行时状态（最快，日常复查用这条）

```sh
iwpriv ra0  stat | grep -i "BSS Transition"   # 2.4G
iwpriv rax0 stat | grep -i "BSS Transition"   # 5G
# 预期输出：WNM BSS Transition Management enable = 1
# 注意：同一输出里的 "WNMNotify enable = 0" 是另一特性（WNM 通知），不是 BTM，勿混淆
```

> 备注：这是日常最快复查命令，看到 `WNM BSS Transition Management enable = 1` 就说明 11v 在驱动层开了。`iwpriv ra0/rax0 stat` 查的是驱动运行时统计，`ra0` 是 2.4G，`rax0` 是 5G。同一输出里的 `WNMNotify enable = 0` 是另一个特性，不是 BTM，不要拿它判断 11v 失败。

#### 3.2 空口能力广播

手机装 Wi-Fi 分析 App，读取信标能力字段，应显示 **802.11ax / 802.11k / 802.11v**。
（Windows 侧抓包在本机不可行，原因见 §5.3。）

> 备注：用手机 Wi-Fi 分析 App 看信标里有没有 802.11k/802.11v，有就说明 AP 在空口广播了能力。信标能力字段就是 AP 对外声明自己支持什么。广播支持不等于客户端一定响应，更不等于客户端一定切换；这一级只验证 AP 有说，不验证客户端有做。Windows 侧抓包不可行的原因记录在 §5.3，避免重复折腾。

#### 3.3 功能级往返测试

```sh
# 11k：先查目标客户端 AID
logread | grep -E "aid_aquire|SETKEYS"
# 发测量请求（格式：Aid!Duration!RegClass!BSSID!SSID!MeasureCh!MeasureMode!ChRegClass!ChReptList）
iwpriv rax0 set "BcnReq=<Aid>!50!13!<BSSID_5G>!<SSID_5G>!64!1!32+1!36#40#44#48#52#56#60#64"
# 成功标志：dmesg 出现调用链
#   MlmeHandler → StateMachinePerformAction → PeerRMAction
#   → RRM_PeerMeasureRepAction → wext_send_bcn_rsp_event

# 11v：向客户端 MAC 发 BTM Request（参数是目标 STA 的 MAC 地址，不是 AID！）
iwpriv rax0 set "SendBTMReq=<CLIENT_MAC>"
# 完整往返的标志：dmesg 出现调用链
#   Send_BTM_Req → BTMSetPeerCurrentState → PeerWNMAction → wext_send_btm_cfm_event
```

**使用建议**：`SendBTMReq` 只用于一次性功能确认，验证通过后不要当常规命令反复用——
每次成功触发产生 3 处内核越界写（§5.4）；`BcnReq` 每次触发 1 处。

**结果判读边界**：dmesg 出现 `Send_BTM_Req` 只代表请求已发出；出现
`PeerWNMAction → wext_send_btm_cfm_event` 才代表收到客户端回包。客户端**可以不响应**
（11v 协议允许，单 AP 无候选列表时尤其常见），"往返通"≠"客户端会执行切换"。
向未关联的 MAC 发送是静默 no-op（iwpriv 返回 OK 但无动作）。实测记录见 §5.5 第 4 条。

> 备注：这两条命令用来做一次性功能确认，不是日常巡检命令。11k 的 `BcnReq` 参数里填的是目标客户端的 AID，11v 的 `SendBTMReq` 填的是目标 STA 的 MAC，两者不要混。看 `dmesg` 时也要分清：出现 `Send_BTM_Req` 只说明请求已经发出，出现 `PeerWNMAction → wext_send_btm_cfm_event` 才说明收到了客户端回包。客户端不响应是 11v 允许的行为，单 AP 没有候选列表时尤其常见，所以“往返通”不等于“客户端会切换”。向未关联的 MAC 发送则是静默 no-op，`iwpriv` 返回 OK 但不会发帧。由于每次成功触发都会产生内核越界写，验证通过后不宜反复执行。

### 4. 持久化与注意事项

1. **reboot**：改动不丢（/etc 下文件）。
2. **sysupgrade**：本固件 `/lib/upgrade/keep.d/wifi-dats` 保留 `/etc/wireless/` 整目录，
   刷机后 DAT 改动**会保留**。但这是该固件自带的保留列表，不保证其他固件也有。
   换固件前检查：`cat /lib/upgrade/keep.d/* /etc/sysupgrade.conf | grep wireless`；
   若缺失，把 `/etc/wireless/` 加入 `/etc/sysupgrade.conf`。
3. **每次固件升级后复核**：`grep -n WNMEnable /etc/wireless/mediatek/*.dat`
   确认改动仍在、且新固件 DAT 结构未变（若官方固件自带该键，以官方为准）。
4. **LuCI 永远不会显示这些选项**（闭源驱动未接入配置框架，见 §5.1），
   以后调整一律改 DAT + 重启。
5. `/root/*.dat.bak` 备份不在默认保留列表，sysupgrade 后会丢（DAT 本身被保留，影响不大）。
6. 查客户端用 `iwinfo <if> assoclist`；驱动 `get_mac_table` 在 busybox iwpriv 下会 segfault。

> 备注：改 `/etc` 下的 DAT 后重启不会丢；sysupgrade 是否保留要看固件的保留列表，升级后要复核。本固件的 `/lib/upgrade/keep.d/wifi-dats` 会保留 `/etc/wireless/` 整目录，所以刷机后 DAT 改动会保留，但这是该固件自带的保留列表，不保证其他固件也有。换固件前先检查保留列表，缺失就把 `/etc/wireless/` 加进 `/etc/sysupgrade.conf`。LuCI 永远不会显示这些闭源驱动选项，以后调整一律改 DAT 再重启。`/root/*.dat.bak` 默认升级会丢，但 DAT 本身被保留，影响不大。查客户端用 `iwinfo <if> assoclist`，不要用 `get_mac_table`，后者在 busybox iwpriv 下会 segfault。

### 7. 升级后复核记录（2026-12-25，固件 r0-6b6cb49）

> 设备以保留配置方式 sysupgrade 到 chasey-dev 26.12.21（r0-6b6cb49，内核 6.12.118，2026-12-16 构建），无线驱动仍为 mt_wifi 7.6.7.3。以下为升级后实测复核结果。

1. **DAT 改动完整保留**：`mt7981.dbdc.b0.dat` 302/303 行、`mt7981.dbdc.b1.dat` 304/305 行的 `RRMEnable=1` / `WNMEnable=1` 均在，行号与 §2 预期一致；新固件的 `/lib/upgrade/keep.d/wifi-dats` 仍保留 `/etc/wireless/`（§4 第 2 条在新固件上成立）。
2. **运行时状态**：重启后 `iwpriv ra0 stat` 与 `iwpriv rax0 stat` 均显示 `WNM BSS Transition Management enable = 1`，两个频段 11v 生效（§3.1 判据通过）。
3. **新固件变化**：新固件开机生成 `DBDC_card0.dat`，其中原生自带 `WNMEnable=1`（188 行）与 `RRMEnable=1;1`（459 行，双值格式）——厂商默认配置已包含 11v，手动追加的 `WNMEnable=1` 从"必需"变为"冗余但无害"，保留或按 §2 回滚皆可。
4. **DAT 文件开机会被重写**：b0/b1 两个文件的 mtime 更新为开机时间（驱动重写），键值未变；属正常现象，复核以键值为准而非文件时间。
5. **每次固件升级后的复核命令**：
   ```sh
   grep -n "^RRMEnable=\|^WNMEnable=" /etc/wireless/mediatek/*.dat
   iwpriv ra0  stat | grep -i "BSS Transition"   # 5G 用 rax0
   ```
   若新固件的 DAT（含 DBDC_card0.dat）已默认带 `WNMEnable=1`，以官方默认行为准，手动改动可删可留。
6. **格式提醒**：`RRMEnable=1;1` 双值格式正是 §2 第 1 步警告的多 section 情形；若在新结构上再用 `sed /a` 补键，先 `grep` 确认每个 section 的键分布，避免插入多条。

> 备注：这一节是 2026-12-25 升级复核的实测记录。结论：DAT 改动跨 sysupgrade 保留、两频段 11v 运行时确认生效；新固件默认已含 11v（DBDC_card0.dat），手动改动不再是必需的。日常复核只需跑 §3.1 的两条 iwpriv 命令加一条 grep 即可。

---

## 第二部分：排查过程（历史记录，供追溯）

> 备注：第二部分是排查历史，不是照做步骤。日常启用只看第一部分即可，排错或追溯证据时再看这里。里面的 strings 分析、dmesg 调用链、WARNING 回溯栈都属于证据记录；历史记录里的失败尝试不要重复踩坑，时间、客户端编号只是当时环境，不要当通用结论。

### 5.1 根因：为什么 LuCI 里没有 11v

- 需求起点：LuCI 找不到 802.11v（BSS Transition）设置；顺带确认 802.11n 支持（✅ 一直支持）。
- netifd 胶水脚本 `/lib/netifd/wireless/mtwifi.sh` **不包含** `wnm_mode`（11v）、
  `ieee80211r`、`rrm`（11k）任何处理代码——不是界面漏看，是闭源驱动未接入配置框架。
- 驱动为 MTK 闭源 `mt_wifi.ko`（非 mac80211），`iwinfo` 可见 `HW Mode(s): 802.11n/ax`。

> 备注：LuCI 里没有 11v，不是界面漏看，而是闭源驱动没接入 netifd/LuCI 配置框架。`mtwifi.sh` 是 netifd 的无线胶水脚本，它不处理 `wnm_mode`、`ieee80211r`、`rrm`，所以继续在 LuCI 里找开关没有意义，正确入口是 DAT 文件。驱动是 MTK 闭源 `mt_wifi.ko`，不是 mac80211，这也是 `iwinfo` 能看到 `802.11n/ax` 但界面没有 11k/v 配置的原因。

### 5.2 驱动能力挖掘（strings 分析 mt_wifi.ko）

驱动二进制中三套协议实现均存在（11k/11v 后经实测确认；11r 仅静态证据）：

| 协议 | 证据 |
|---|---|
| 11k | `bDot11kRRMEnable`、`RRM_*`、`BndStrg_Send_NeighborReport`、iwpriv 键 `RrmEnable`/`RRMEnable` |
| 11v | `bDot11vWNMEnable`、完整 BTM 状态机（`BTMStateMachineInit`、`ReceiveBTMQuery/Req/Rsp`）、`WNM_ReadParametersFromFile`、字符串 `WNMEnable` |
| 11r | **仅静态证据（strings），未实测**：`FT_AuthReqHandler`、`FToverDS` 等符号 + iwpriv 键 `ftenable`/`ftmdid`/`ftr0khid`/`ftric`/`ftotd` |

关键结论：

- **11v 开关走 DAT 配置文件**（`WNM_ReadParametersFromFile` 读取）。
- iwpriv 实测只认 `RrmEnable`/`RRMEnable`（大小写不敏感）；
  `WNMEnable`、`Dot11vWNMEnable`、`Dot11kRRMEnable`、`BTMEnable`、`FtSupport`、
  `Monitor`、`sniffer_mode` 均返回 Invalid argument。
- `SendBTMReq` 与 `BcnReq` 在同一张 iwpriv 参数表，可主动触发功能测试（§3.3）。

> 备注：驱动二进制里 11k/11v 的实现存在，并且后来经过实测确认；11r 只有 strings 静态字符串证据，没有实测。`strings` 只能证明二进制里“可能有”相关符号，不等于一定可用。iwpriv 实测只认 `RrmEnable`/`RRMEnable`，`WNMEnable` 等键不走 iwpriv 而走 DAT；`SendBTMReq` 和 `BcnReq` 在同一张 iwpriv 参数表里，因此可以用来做功能测试。

### 5.3 空口验证手段的尝试（均记录以免重蹈覆辙）

| 方法 | 结果 |
|---|---|
| 路由器上 `tcpdump -i ra0` | ❌ 只见数据帧；信标由固件生成，不过主机协议栈 |
| Windows + Npcap 1.50 | ❌ 受控访问模式只上送数据帧 |
| 升级 Npcap 1.89（勾选 raw 802.11/monitor，`Dot11Support=1`）+ 重启服务/重绑定网卡 | ❌ Intel BE200（驱动 24.20.0.4 / Netwaw18.sys）仍不上送管理帧，疑不支持 Npcap 监听模式 |
| Wireshark 5.0 etwdump | ❌ 无输出（provider 参数问题，未深究） |
| 路由器 apclix0 做监听 | ❌ `Monitor=1` 等键均不被接受 |
| **手机 WiFi 分析 App** | ✅ **最终采用**，成功读取信标能力字段 |
| 驱动内 `BcnReq`/`SendBTMReq` | ✅ 功能级验证（§3.3） |

> 备注：这一节是“哪些抓包方法失败了”的避坑记录，最终可用的是手机 Wi-Fi 分析 App 加驱动内测试命令。闭源固件生成的信标不过主机协议栈，所以路由器上 `tcpdump` 看不到；Windows 网卡也不一定上送管理帧。不要因为 `tcpdump` 看不到信标就以为 11k/v 没开，按这一节记录避免重复折腾。

### 5.4 测试中的 WARNING 记录（字段跨界 memcpy）

**定性**：在当前没有用户态 daemon 消费这些事件的前提下，未观察到实际影响；
但每处都是内核内存越界写，叠加 §5.6 的驱动漏洞披露背景，**不宜作为日常操作反复触发**。

| # | 触发场景 | 位置 | 尺寸 | 所在路径（如实描述） |
|---|---|---|---|---|
| 1 | 11k BcnReq | `rrm.c:2220` | 3 → 0 | 测量报告向用户态转发的事件构造 |
| 2 | 11v SendBTMReq | `Send_BTM_Req+0x290`，ap_cfg.c:26903 | 4 → 0 | **请求帧构造**（不是事件转发；帧确实发出且客户端有回帧，故"不影响空口收发"本次实测成立，但归类应为发送构造路径） |
| 3 | 11v SendBTMReq | `BTMSetPeerCurrentState+0x304`，wnm.c:2025 | 4 → 0 | BTM 对端状态迁移时的 WNM 帧可变字段拷贝 |
| 4 | 11v SendBTMReq | `wext_send_btm_cfm_event+0x108`，wnm.c:191 | 9 → 0 | **发给用户态的确认事件构造**——事件本身是畸形的；今天无人消费故无感，将来若接入漫游 daemon，这条路径会直接喂垃圾数据 |

各次测试后 AP 与全部客户端在线状态正常。

> 备注：这些 WARNING 来自测试命令构造事件时的字段跨界 `memcpy`，本质是内核内存越界写。当前没有用户态 daemon 消费这些事件，所以没有观察到实际影响；但这不等于路径无害，尤其是 `wext_send_btm_cfm_event` 构造出来的确认事件本身是畸形的，将来若接入漫游 daemon，这条路径会直接喂垃圾数据。从触发次数看，`SendBTMReq` 每成功一次约产生 3 处越界写，`BcnReq` 约 1 处，因此这些命令只适合做一次性功能确认，不应作为日常操作反复触发。

### 5.5 排查过程中的关键判断与纠错

1. **未文档化键的黑盒风险**：`WNMEnable` 是从 strings 推断的键，DAT 解析器处理属黑盒；
   重启前无法从日志确认（驱动加载时不打印 WNM 解析日志），只能事后空口验证。
   更稳妥的通用流程：改前 `dmesg -C` → 重启 → `dmesg | grep -i wnm` 先看有无报错 →
   再空口验证；保留有线/串口恢复路径。本次实际风险未兑现（WiFi 正常拉起）。
2. **SendBTMReq 格式纠错**：先按 BcnReq 习惯试 `5!0`、`5-0` 等数字格式全被拒；
   实测参数就是**目标 STA 的 MAC 地址**，与 AID 无关。另实测：向未关联的 MAC
   发送是**静默 no-op**（iwpriv 返回 OK、dmesg 无任何条目、不发帧）——与
   "格式错误返回 Invalid argument"行为不同，排查时勿混淆。
3. **iwpriv 临时键**：期间用过 `iwpriv ra0/rax0 set RrmEnable=1`（重启失效），
   与 DAT 原值一致，无副作用。
4. **SendBTMReq 复测汇总**（CLIENT_A = 测试客户端 Intel BE200；其余为同网其他客户端）：

   | 时刻 | 接口 | 目标 | 结果 |
   |---|---|---|---|
   | T+0 | rax0 | CLIENT_A（已漫游离开） | 静默 no-op |
   | T+1 | rax0 | CLIENT_B | `Send_BTM_Req` 发出；3s 内未见回包 |
   | T+2 | rax0 | CLIENT_B | dmesg 空（未重现，原因未深究） |
   | T+3 | rax0 | CLIENT_C | `Send_BTM_Req` 发出；8s 内未见回包 |
   | T+4 | **ra0（2.4G）** | CLIENT_D | `Send_BTM_Req` 发出 → **2.4G 发送路径确认**；8s 内未见回包 |
   | T+5 | rax0 | CLIENT_A（已回连） | `Send_BTM_Req` 发出；5s 内未见回包 |

   结论：发送路径两频段均稳定触发；**完整往返只在最初那次观察到**（CLIENT_A/BE200 回包）。
   客户端对无候选列表的 BTM Request 不响应属 11v 合法行为，与 §3.3 的判读边界一致。

5. **因果对应（证据加固）**：完整往返那次测试 dmesg 先清空、随后同一 shell 内连续执行，
   全部 BTM 条目落在 1.25 秒窗口内；WARNING 回溯栈直接显示
   `Set_SendBTMReq_Proc → Send_BTM_Req`，证明发送源自本命令而非客户端自发 WNM 帧；
   窗口内无 assoc/disassoc 事件（最近一次关联在 ~290 秒前），回包方为当时唯一在网的
   BE200 客户端。**注意**：实测 dmesg（printk）时间戳比 `/proc/uptime` 慢约 1 秒，
   跨源对时勿直接相等比较。

6. **客户端真实漫游事件**：测试期间 CLIENT_A 曾从本 AP 离开（`MacTableDeleteEntry`），
   漫游到同名 SSID 的子 AP（LAN 侧、无 SSH，只能按 MAC 识别），之后又回到本 AP。
   时间上在 BTM 测试后约 1 分钟，但请求中无候选列表，因果未证实（信号驱动漫游
   同样可解释）；仅说明该网络的客户端漫游机制在工作。

> 备注：这一节记录了几个容易踩的坑。`SendBTMReq` 的参数是目标客户端 MAC，不是 AID，先按 `BcnReq` 习惯试数字格式会被拒；向未关联的 MAC 发送是静默 no-op，`iwpriv` 返回 OK 但实际不发帧，和格式错误返回 Invalid argument 不是一回事。复测汇总里，发送路径在两个频段都能稳定触发，但完整往返只在最初那次观察到，客户端不响应无候选列表的 BTM Request 是 11v 合法行为。因果对应部分用 dmesg 时间窗和回溯栈证明发送源自本命令，但 dmesg 时间戳与 `/proc/uptime` 不要直接相等比较。客户端真实漫游事件的时间在 BTM 测试后约 1 分钟，但请求中没有候选列表，因果未证实，不能写成“BTM 导致漫游”。

### 5.6 遗留事项 / 后续可选

1. **2.4G 功能级往返**：2.4G 的发送路径已确认（§5.5 第 4 条），但完整往返（客户端回包）
   只在 5G 观察到；如需闭环，可在 2.4G 用会响应的客户端重试。手机 App 复核
   2.4G SSID（`<BSSID_2.4G>`）信标显示仍属可选项。
2. **11r**：多 AP 组网时优先试 iwpriv 键 `ftenable`/`ftmdid`/`ftr0khid`/`ftric`/`ftotd`
   （小写、在 iwpriv 参数表中，未实测）；DAT 路线的 `FtSupport`/`FtMdId` 是否被认未验证。

3. **日志调试键**：strings 中存在 `DebugLevel`、`hwautodebug`（未实测）；
   用户态无 daemon 消费 `wext_send_*_event`，不会有 daemon 日志。

> 备注：还没闭环的是 2.4G 完整往返、11r 实测和日志调试键实测。2.4G 的发送路径已经确认，但客户端回包只在 5G 看到；要闭环需要找会响应的客户端在 2.4G 重试。11r 的 `ftenable`/`ftmdid` 等键只是候选，未实测，单 AP 不必折腾，多 AP 组网再试。日志调试键 `DebugLevel`、`hwautodebug` 也未实测，而且用户态没有 daemon 消费 `wext_send_*_event`，所以不会有 daemon 日志。不要把“未验证”写成“已支持”。

---

## 文档信息

- 本发布版基于内部排查记录 v2.1 转写，隐去 MAC / SSID / IP 等标识信息；
  内部记录保留完整原始值与逐条时间戳。
- 技术结论、命令、行号与证据链与内部记录一致。
- 2026-12-25 修订：新增 §7 升级后复核记录（固件 r0-6b6cb49，DAT 改动保留、两频段 11v 生效、新固件默认已含 WNMEnable）。

> 备注：发布版隐去了 MAC、SSID、IP 等标识信息，技术结论、命令、行号和证据链与内部记录一致；内部记录保留完整原始值和逐条时间戳。读者照做前先替换尖括号占位符，涉及行号、接口名、键名时以自己固件的实际输出为准。