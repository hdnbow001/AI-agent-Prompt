# Agent使用：无PS ELF的XSDB下发/回读调试方法

更新时间：2026-12-02 16:50（Asia/Shanghai）。适用版本：AEBDEB工程、Vivado Lab/XSDB 2020.2、impl_1_20261125_005448。本文依据当前脚本及已定位的板测记录编写；文档编写阶段没有连接设备、初始化PS、清页、Apply或启动监视。文档状态：静态核验，待用户审核，未ACCEPTED。

## 1. 先理解“无需ELF”的实际含义

本方法用PC上的XSDB经JTAG/PSU调试访问路径直接读写PS地址空间，PL中的现有硬件负责消费配置、产生返回数据。主机JSON由PowerShell入口调用Python转换成受审核的寄存器/DDR写计划，再由XSDB Tcl执行；不是把JSON发给一段板上PS程序解析。

因此不需要创建Vitis应用、不需要导入/下载PS ELF，不要求先让APU进入Running。本方法不执行CPU的`dow`、`con`、`stop`或通过ELF符号访问内存。**不需要ELF不等于不需要PS初始化**：DDR、PS时钟、AFI接口宽度、PS/PL隔离和复位仍必须正确。仅下载PL bit不能替代这些步骤。

本方案也不证明任意既有固件都能无扰动共存。如果已有CPU程序占用RX/TX页、配置同一外设或依赖当前DDR/时钟，必须先明确其归属；不得在其业务运行中重复psu_init、清页或靠强制访问绕过冲突。

## 2. 固定工程、工具和最后一次好用版本

实际Git/工程根是：

```text
D:/hd_filestore/vivado2020.2_source/6L/DCU200/DCU200_6L04_AEBDEB/smart_servo_2020.2
```

默认聊天cwd可能是CEB_V2，不能在该目录执行本工程命令。接手先读本仓库AGENTS、用户指南、HANDOFF/TASKS，核对分支/HEAD/差异，保留未提交成果。下面是现有入口，不要重新发明第二套下发器：

|用途|相对本工程根路径|
|---|---|
|完整PS初始化封装|[xsdb_tcl/init_6l.tcl](../init_6l.tcl)|
|XSA原始生成初始化|[xsdb_tcl/init/impl_1_20261125_005448/psu_init.tcl](../init/impl_1_20261125_005448/psu_init.tcl)|
|版本及哈希绑定|[manifest.json](../init/impl_1_20261125_005448/manifest.json)|
|JSON下发|[apply_6l.ps1](../apply_6l.ps1)、[command.json](../command.json)|
|连续回读|[watch_6l.ps1](../watch_6l.ps1)，无启动参数|
|公共实现|[common_6l.ps1](../common_6l.ps1)、[sixl.py](../sixl.py)、[sixl_worker.tcl](../sixl_worker.tcl)|

初始化入口最后一次用户完整执行通过的版本，已在本地提交`76bc142`。用户记录显示PLL在重试第6次读到38，随后所有DDR/AFI、PL身份、总闸/反馈检查通过，最后打印`PSU_INIT_CHECKS_PASSED`。不要退回“仅等待1秒”的首版，也不要再次要求用户逐项补初始化尾段。它仍依赖同目录归档原始Tcl，不是可脱离工程独立搬走的单文件。

当前绑定制品位于`smart_servo.runs/impl_1_20261125_005448/`，文件名固定top.bit/top.ltx/top.xsa：

|对象|SHA-256|
|---|---|
|top.xsa|fef912bbeabc82094ef4d48619d2a80933c08651b663c62be7b30ce6606b263c|
|top.bit|ac76d3d12cc44d24245ae6252f6ee77f665ce5756cc6bc1e01b38a8a57ee6d1a|
|top.ltx|9bfc4b73ae4372d8e6dca9c0d2b73f929d4c2b930c89c35c622ab9101cb1a69f|
|归档psu_init.tcl|8b1c2f6298be2608f7e5781d46da472b42c473f7dc0ae098a114aabbb0bb0a56|

XSDB：`D:/file_install/vivado_lab2020.2/Vivado_Lab/2020.2/bin/xsdb.bat`。服务器：`tcp:127.0.0.1:3121`。使用匹配2020.2的hw_server，不自动重启用户GUI或服务器。按PSU名称且要求唯一目标，禁止固定目标编号或看到多个设备时随便选第一个。

## 3. 正确从XSA获得并封装psu_init

### 3.1 XSA是版本依据，原始Tcl由工具生成

XSA是ZIP容器。当前已核实成员包含design_1.hwh、psu_init.tcl/c/h/html及top.bit。`psu_init.tcl`为849106字节，已原样归档，不能编辑、转换换行或“清理空白”。现`.gen`同名Tcl与发布XSA有SPI1/MIO差异，不能混用；临时目录或文件名相同也不是匹配证明。

Agent为新XSA维护初始化时，按以下顺序操作：

1. 记录实际XSA路径、SHA256及对应bit/ltx的来源。读取HWH的PS配置和地址映射，核实DDR、PS参考时钟、启用的HPM/HP接口及宽度，核实当前RTL消费的寄存器和DDR地址。XSA地址映射不是任意写入授权。
2. 从**这份XSA**提取唯一匹配的原始psu_init.tcl，以字节流写入新的版本归档目录，使用CreateNew语义拒绝覆盖，保存长度/哈希及来源清单。不得手工拼DDR训练、PLL、MIO或AFI寄存器常量。
3. 若XSA内包含bit，核对包内bit与准备下载的外部bit哈希一致。LTX不必存在于XSA，需单独核对来源和核/探针匹配。没有bit成员就记录缺口，不能声称完成包内外匹配。
4. 若新XSA没有初始化Tcl，停止复用旧版本，使用匹配版本Vivado/HSI的受控硬件初始化生成流程取得输出并核对；不能依据当前旧板的掩码表自行补一份新psu_init。此文没有验证一个可用于所有平台的生成命令。
5. 保留原始生成文件，只编写项目外层封装：目标选择、source、执行、限定异常处理、状态/身份检查、错误退出和访问模式恢复。新版本的执行顺序及恢复分支必须重新核对生成文件，不自动继承005448的特殊超时续接。

当前版本可在VS Code PowerShell执行下面的**离线只读校验**，不连接板卡、不提取或覆盖文件：

```powershell
$ProjectRoot = 'D:\hd_filestore\vivado2020.2_source\6L\DCU200\DCU200_6L04_AEBDEB\smart_servo_2020.2'
Add-Type -AssemblyName System.IO.Compression.FileSystem
$xsaPath = Join-Path $ProjectRoot 'smart_servo.runs\impl_1_20261125_005448\top.xsa'
$zip = [IO.Compression.ZipFile]::OpenRead($xsaPath)
try {
    foreach ($member in @('psu_init.tcl', 'top.bit')) {
        $entry = $zip.GetEntry($member)
        if ($null -eq $entry) { throw "XSA member missing: $member" }
        $stream = $entry.Open()
        $sha = [Security.Cryptography.SHA256]::Create()
        try {
            $inside = ([BitConverter]::ToString($sha.ComputeHash($stream))).Replace('-', '').ToLowerInvariant()
        } finally { $sha.Dispose(); $stream.Dispose() }
        $relative = if ($member -eq 'psu_init.tcl') {
            'xsdb_tcl\init\impl_1_20261125_005448\psu_init.tcl'
        } else { 'smart_servo.runs\impl_1_20261125_005448\top.bit' }
        $outside = (Get-FileHash -LiteralPath (Join-Path $ProjectRoot $relative) -Algorithm SHA256).Hash.ToLowerInvariant()
        if ($inside -ne $outside) { throw "Archive mismatch: $member" }
        "$member : MATCH $inside"
    }
} finally { $zip.Dispose() }
Get-FileHash -LiteralPath $xsaPath -Algorithm SHA256
```

### 3.2 当前init_6l.tcl的实际执行合同

封装自动连接服务器、选择唯一PSU、保存force-mem-accesses模式，在全局作用域source原始Tcl并执行psu_init；全局作用域处理避免供应商过程/数据变量被放入错误namespace。`source原始Tcl`仅定义过程和表，单独执行它没有完成初始化。

仅当psu_init报`FD4023E4 MASK 0x00000010`的已知PCIe PLL等待超时时，封装才进入恢复分支：立即读取状态，最多30次1秒等待，bit4锁定后再检查DDR Normal，然后依次执行init_peripheral、psu_peripherals_powerdwn_data、psu_afi_config、psu_ddr_qos_init_data。其他错误或未锁定必须停止，不是跳过失败、不重跑整段初始化。

之后核对以下条件，再调用psu_ps_pl_isolation_removal、psu_ps_pl_reset_config，最后逐字检查PL身份及总闸/反馈。无论成功失败均尝试恢复原force设置；没有硬件配置回滚，也不会自动重试整个流程。

|地址（十六进制）|检查|该版正常值|
|---|---|---|
|FD070004|与7相与=1，DDR Normal|00000001|
|FF419000|与300相与=0，LPD HPM32位|00000000|
|FD615000|与F00相与=100，FPD HPM0/1为64/32位|00000100|
|FD380000/FD380014|低2位=1，HP0读写64位|000003B1|
|FD390000/FD390014|低2位=1，HP1读写64位|000003B1|
|FD3A0000/FD3A0014|低2位=1，HP2读写64位|000003B1|

表是005448版本的核对值，不是建议整字强写的配置表。不要把HP控制整字写成1，丢失3B1中的其他字段。DDRC Normal不替代DDR真实读写验证。

0x80000100起8个身份字应为：`00020602 364C3034 6C696472 6C696472 6C696472 6C696472 4265636B 20260920`。0x80000120和0x800004FC的bit0在首次冷启动下发前均应0。

## 4. VS Code PowerShell：一次完整冷启动

### 4.1 运行前提

- 停止watch/其他下发者，外部功放/执行机构保持禁用；确认调试owner=0、sys_en_test=0。init脚本不操作也不核验这两个VIO条件，不能用sys_en_fb=0代替。
- 冷启动重新上电，按已有授权下载匹配005448的bit，关联匹配LTX用于硬件调试。本文命令不自动编程、不下载ELF。
- VS Code打开集成终端并选择PowerShell。源码绑定、工具依赖和当前JSON都在本工程，不能只复制ps1到别处运行。

在PowerShell运行：

```powershell
cd 'D:\hd_filestore\vivado2020.2_source\6L\DCU200\DCU200_6L04_AEBDEB\smart_servo_2020.2\xsdb_tcl'
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& 'D:\file_install\vivado_lab2020.2\Vivado_Lab\2020.2\bin\xsdb.bat'
```

提示符变成`xsdb%`后，只执行这一条**Tcl命令**：

```tcl
source {D:/hd_filestore/vivado2020.2_source/6L/DCU200/DCU200_6L04_AEBDEB/smart_servo_2020.2/xsdb_tcl/init_6l.tcl}
```

不要把PowerShell命令粘进xsdb%，也不要在PowerShell把Tcl的source当作文件执行命令。正常流程无需另外手动connect、psu_init、补AFI或释放复位。成功标志：

```text
PSU_INIT_CHECKS_PASSED: DDR/AFI/PL identity and gate checks passed
```

用户最后一次成功记录：PLL状态01/00/28后在第6次重试到38，后续检查全部通过。这证明已知超时可在条件满足后自动续接，不保证每次都恰好6秒锁定。出现INIT FAILED或其他错误立即停止，不往下Apply。

### 4.2 首次冷启动RX页处理：与PSU初始化分开

init成功会明确打印RX untouched。当前冷启动曾出现RX全1；在当前版本首次下发前，必须确认RX已按本节初始化。此动作会写DDR，只有获准、总闸/反馈0、owner0/sys_en_test0、无其他写入者且DDR/AFI/身份检查已通过时执行一次；重复Apply不清页。**不清TX，不批量清DDR。**

仍在上一步的同一xsdb%会话，可执行以下有备份、失败检查和自身映射清理的完整块。备份位于xsdb_tcl/outputs下唯一文件名；已有memory map时保留并停止，由Agent核对访问权限，不自动删除或替换。此块是基于已板测RX流程整理的文档示例，未在本轮重新板测。

```tcl
set sixl_added_maps {}
set sixl_rx_rc [catch {
    if {![string match "No memory regions currently set*" [string trim [memmap -list]]]} {
        error "Existing memory map: preserve and inspect before RX initialization"
    }
    memmap -addr 0x20000000 -size 0x3000 -flags 3
    lappend sixl_added_maps 0x20000000
    memmap -addr 0x80000000 -size 0x500 -flags 3 -alignment 4
    lappend sixl_added_maps 0x80000000
    if {([mrd -size w -value 0x80000120] & 1) || ([mrd -size w -value 0x800004FC] & 1)} {
        error "PS gate/feedback must both be zero"
    }
    set sixl_words [mrd -size w -value 0x20002000 512]
    if {[llength $sixl_words] != 512} {error "RX backup length mismatch"}
    set sixl_dir {D:/hd_filestore/vivado2020.2_source/6L/DCU200/DCU200_6L04_AEBDEB/smart_servo_2020.2/xsdb_tcl/outputs}
    file mkdir $sixl_dir
    set sixl_backup [file join $sixl_dir "rx_before_[clock seconds]_[clock clicks].txt"]
    set sixl_file [open $sixl_backup {WRONLY CREAT EXCL}]
    puts $sixl_file $sixl_words
    close $sixl_file
    puts "RX_BACKUP=$sixl_backup"
    mwr -size w 0x20002000 0 512
    foreach sixl_delay {0 100} {
        after $sixl_delay
        set sixl_words [mrd -size w -value 0x20002000 512]
        if {[llength $sixl_words] != 512} {error "RX verify length mismatch"}
        foreach sixl_word $sixl_words {
            if {$sixl_word != 0} {error "RX zero readback mismatch; stop"}
        }
    }
    puts "RX_ZERO_VERIFIED: 512 words, immediate and 100ms"
} sixl_rx_message]
foreach sixl_map $sixl_added_maps {
    if {[catch {memmap -addr $sixl_map -clear} sixl_cleanup_message]} {
        set sixl_rx_rc 1
        append sixl_rx_message " Mapping cleanup failed: $sixl_cleanup_message"
    }
}
if {$sixl_rx_rc} {error $sixl_rx_message}
```

成功后，或本次已明确不需首次清页时，退出初始化XSDB返回PowerShell：

```tcl
disconnect
exit
```

不要直接反复source旧证据目录的initialize_rx.tcl：旧脚本把备份写到固定rx_before.txt，存在覆盖历史备份的问题。日常也不要每次执行初始化/清页；两者都是冷启动建立访问条件的步骤。

## 5. VS Code PowerShell：编辑并下发JSON

另开或复用PowerShell终端1：

```powershell
cd 'D:\hd_filestore\vivado2020.2_source\6L\DCU200\DCU200_6L04_AEBDEB\smart_servo_2020.2\xsdb_tcl'
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
# 可直接在VS Code编辑现有command.json；确认参数后执行：
.\apply_6l.ps1 -Config .\command.json -Apply
```

不要要求用户另建preflight.json；当前正常入口不需要它。不要修改source binding或校验标志以绕过源码变动提示。sixl.py按当前受审RTL字段/地址及掩码编译计划，不能把任意地址塞进JSON，不能把旧CEB/6F配置当作本工程配置。

当前文件内容是J6=AEB、J4=DEB/BiSS，四路驱动功放Enable/Reset为0，DAC名义P−N目标为±1/±2/±3/±4V，runtime.ps_sys_en_after=true。**Apply最后会启动PS总使能及相关业务触发**，不是只改文件或DAC。读取当时JSON实际内容，不用name或本段历史摘要替代检查；功放禁用不等于所有PL业务停止。

Apply执行：按掩码暂停PS总使能，等待反馈0并复查；先关四路功放RX位，再写受审配置；即时/延迟回读验证，最后按JSON决定总使能。失败尝试关闸，不恢复旧运行态。固定等待不是AXI在途事务已全部结束的证明，PS反馈也不证明VIO覆盖关闭。

成功提示为`LIVE_DDR_READBACK_VERIFIED`，表示目标DDR/寄存器命名字段的回读验证通过；不等于PL接受、DAC物理电压正确、编码器CRC或EtherCAT通信通过。该版现配置编译为164项命名写入，暂停动作另计，数量随配置/工具版本变化，不作为跨版本硬判据。

结果在xsdb_tcl/outputs/<时间>_apply/，保留实际生成的plan.json/plan.tsv、身份/前后快照、worker日志和返回状态。不要清理旧会话或覆盖证据。

## 6. VS Code PowerShell：启用连续回读

VS Code分屏/另开PowerShell终端2：

```powershell
cd 'D:\hd_filestore\vivado2020.2_source\6L\DCU200\DCU200_6L04_AEBDEB\smart_servo_2020.2\xsdb_tcl'
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\watch_6l.ps1
```

无启动参数，真实设备每1秒回读/原位刷新；Q无需回车，或Ctrl+C退出，等待提示符返回再关闭终端。建议终端至少140列、30行；空间不足可放大终端，完整记录仍存于outputs/<时间>_watch/。frame.txt为当前快照，frames.jsonl为连续记录，保留worker/传输诊断。不要重新向用户引入MaxFrames、离线预览或刷新参数。旧worker必须退出重启，才会加载改过的脚本。

watch只读RX/TX/寄存器，不写业务页，不操作VIO/ILA/CPU，不自动初始化或下载。修改配置可重复Apply，不重新上电、psu_init或清RX。为使诊断易归因，建议先Q停止watch→Apply成功→重启watch；工具设计允许正常时另一终端只读，但并发读取不保证与写入原子一致，双客户端无扰动能力仍有现场验证边界。禁止同时跑两个Apply或其他写入者。

主机需要Python3.9+；common_6l.ps1依次寻找SIXL_PYTHON、有效python.exe和Codex捆绑运行时，跳过WindowsApps商店别名。watch无参数，若找不到Python，在**每个终端**先设置：

```powershell
$env:SIXL_PYTHON = 'C:\实际安装路径\python.exe'  # 改成已核实存在的解释器
Test-Path -LiteralPath $env:SIXL_PYTHON
.\watch_6l.ps1
```

该路径是需替换的示例，不是本机已核实安装路径；不要把Python缺失误判为PSU或JTAG故障。Tkinter只在现有离线Tcl模型测试使用，不是要求目标板运行Python。

## 7. mrd/mwr、内存映射与回读判据

|窗口|当前地址/长度|访问约定|
|---|---|---|
|PL→host返回TX|0x20000000，2KiB|普通回读512个32位word，不清零|
|host→PL配置RX|0x20002000，2KiB|已授权首次初始化/Apply才写；回读512word|
|控制/身份寄存器|0x80000000起，当前映射0x500字节|32位MMIO，4字节对齐|
|PS总使能/反馈|0x80000120 / 0x800004FC|bit0；用途不同，不能当VIO覆盖证明|

XSDB的`-size w`是32位，数量512表示2048byte；RTL很多字段是64位槽，不能把512word当512个64位字段。当前TX/RX页头与逻辑字段索引不总相同，必须用sixl.py/当前RTL解码，不能凭逻辑槽号猜物理偏移。

普通业务读使用`mrd -size w -value 地址 数量`，写使用`mwr -size w`及命名计划的掩码。当前worker在空memory map时建立DDR 0x20000000/0x3000及寄存器0x80000000/0x500，后者显式alignment4。flags3用于兼容Apply客户端的映射权限，不表示watch执行写操作。已有映射保持不变，工具只清理自身新增映射。mapping是调试器访问描述，不是DDR硬件初始化。

init_6l检查PS控制器时使用-force，普通Apply/watch不依赖-force、停核或cache bypass。初始化恢复原force设置，也不意味着能改变用户会话原本的设置。不能把初始化期force用法推广为业务读写失败时的通用绕过方法。

DDR RX回读正确只证明存储值；TX变化证明当时有返回变化，不证明同一帧或业务值新鲜。页读取可能跨PL更新；页头前后相同也不能单独证明整页原子一致。ReadSeq/Age是主机侧序号/时间，不是PL完成序号。没有通用cache一致性保证；其他CPU若运行并缓存同页，需要另核共享内存合同，不能擅自停核/flush来伪造在线无扰动。

当前固件未将DEB CRC、有效帧/完成/timeout计数映射到DDR/寄存器，面板显示NOT_EXPORTED是能力边界，不能伪造0；E/T是sync_error/ack_timeout，不是编码器CRC。DEB位置0或变化均不能证明BiSS有效。12月2日另经ILA定位J4 CH4的32位编码器/28位接收不匹配，XSDB初始化成功不会修复该问题，见[DEB交接报告](../../docs/DEB_BISSC_DEBUG_HANDOFF_20261202.md)。

## 8. Agent故障处置与授权边界

|现象|先查|禁止据此执行|
|---|---|---|
|特定FD4023E4超时|让新版封装条件轮询；30次后不锁则保留日志停止|盲跳PLL、吞掉所有异常或重跑整段|
|身份稀疏/错读、写后不符|XSA/bit配套、DDRC/AFI、MMIO32及对齐、memory map|凭经验改宽度/整字清AFI或强制写|
|RX全1|首次启动是否初始化、归属/闸/owner及备份|业务运行中清RX、清TX或清整个DDR|
|源码绑定拒绝|真实RTL/地址合同是否变更，重新审查工具适配|直接改hash/禁用校验|
|已有memory map拒绝访问|列映射，保持其他客户端映射及权限边界|删除所有映射或擅加force|
|循环回读卡住/旧字段|看会话日志、退出旧worker、重启新版；必要时查自身PID|杀全部XSDB/hw_server或抢GUI|
|寄存器正确但配置未生效|owner/sys_en_test覆盖、实际PL命令总线/握手、ILA|只凭VIO输出缓存或DDR回读宣布生效|

VIO接管不是只读动作。当前debug owner1会暂停PS收发并抑制驱动，切入前明确授权，结束恢复并记录实际状态；不要在Apply/watch会话顺手接管。初始化/清页/下发/下载各自有副作用，文档及历史授权不替代当前任务授权。

## 9. 验证证据与交付规范

- 最后完整初始化：用户在本聊天实际执行新版init_6l，PLL第6次重试到38，DDR/AFI/身份/闸全部通过。本地脚本版本76bc142；18项离线初始化故障注入另见[封装验证](../../docs/verification/PSU_INIT_WRAPPER_20261202.md)。离线测试不替代该板测记录，聊天记录也不自动成为整系统验收。
- RX和Apply历史板测：[DDR恢复报告](../../docs/verification/HW_DDR_RECOVERY_20261202_1025/REPORT.md)，512word即时/100ms零回读、164项Apply、40次TX快照变化；[重复Apply报告](../../docs/verification/HW_REPEAT_APPLY_20261202_111032/REPORT.md)记录自动暂停和恢复。不是本轮文档任务重新跑硬件。
- 当前实现与字段以源码/manifest为准；[完整用户手册](XSDB_6L_USER_GUIDE.md)保留细节和历史时点，早期“未板测”描述不覆盖之后新版用户完整运行通过记录。

Agent每次交付需列实际文件、工具命令、日志/哈希、成功和未验证部分，更新HANDOFF/TASKS；未经用户确认不标ACCEPTED。修改前建立本地检查点，不自动push或修改治理模板。本轮仅新增本文及验证记录，更新文档入口和交接，详见[文件与核验清单](../../docs/verification/XSDB_AGENT_METHOD_20261202.json)。不把方法文档任务扩大为新脚本、硬件恢复、构建或下载。
