---
name: wsl-usb-windows-download
description: 在 Windows + WSL2 环境中识别、挂载和安全卸载 USB 存储设备，并在 WSL 与 Windows 下载目录之间访问、复制文件。适用于 usbipd-win、U 盘、SD/TF 读卡器、exFAT/FAT32/NTFS/ext4 等场景。
---

# WSL USB 挂载与 Windows 下载目录工作流

## 目标

帮助用户完成以下工作：

1. 判断 U 盘是否已由 Windows 识别。
2. 判断是否需要 USB/IP 直通到 WSL2。
3. 在 WSL 中识别 USB 存储设备及其分区。
4. 根据文件系统类型挂载 U 盘。
5. 访问 Windows 下载目录，并在 Windows 与 WSL 之间复制文件。
6. 安全卸载并断开 USB/IP 设备。

## 重要原则

- **先识别，后操作。** 不得猜测 `/dev/sdX`；每次连接后都重新执行 `lsblk`。
- **禁止擅自格式化。** 未经用户明确要求，不运行 `mkfs.*`、`fdisk` 写入操作、`parted` 修改分区或清除磁盘签名。
- **区分 Windows 盘符挂载与 USB/IP 直通。** 若只需访问 U 盘文件，优先使用 Windows 自动挂载的 `/mnt/<盘符>`，不必使用 usbipd。
- USB/IP 将设备交给 WSL 后，Windows 通常不能同时访问该设备。
- 写入前检查文件系统状态；出现异常断开或 dirty-volume 警告时，先备份重要数据并检查文件系统。
- 对生产固件、烧录介质或唯一数据副本，优先只读检查和备份。
- 只有在确认分区、文件系统和目标挂载点后才执行 mount。

## A. 判断当前 WSL 环境

在 WSL 中执行：

```bash
uname -r
cat /proc/version
ls -lah /mnt
```

判断 WSL 版本可在 Windows PowerShell 执行：

```powershell
wsl -l -v
```

若 U 盘在 Windows 资源管理器中有盘符（例如 E:），先尝试：

```bash
ls -lah /mnt/e
df -hT /mnt/e
```

若能正常访问，直接使用 `/mnt/e` 即可，不需要 usbipd。

## B. Windows 下载目录与 WSL 互通

### 找到 Windows 用户目录

在 Windows PowerShell 执行：

```powershell
$env:USERPROFILE
```

常见下载目录为：

```text
C:\Users\<Windows用户名>\Downloads
```

在 WSL 中通常可通过以下路径访问：

```bash
ls -lah /mnt/c/Users
```

也可让 Windows 输出准确路径，再转换为 WSL 路径：

```powershell
wsl wslpath -a "$env:USERPROFILE\Downloads"
```

在 WSL 中使用：

```bash
WIN_DOWNLOADS="$(wslpath -u 'C:\Users\<Windows用户名>\Downloads')"
ls -lah "$WIN_DOWNLOADS"
```

若用户名不确定，可从 WSL 查询 Windows 用户目录：

```bash
cmd.exe /c 'echo %USERPROFILE%'
```

然后将返回的 Windows 路径交给 `wslpath -u` 转换。

### 从 Windows 下载文件

在 Windows PowerShell 中下载：

```powershell
Invoke-WebRequest -Uri "https://example.com/file.zip" -OutFile "$env:USERPROFILE\Downloads\file.zip"
```

或在 WSL 中直接写入 Windows 下载目录：

```bash
WIN_DOWNLOADS="$(wslpath -u "$(cmd.exe /c 'echo %USERPROFILE%' | tr -d '\r')")/Downloads"
curl -L "https://example.com/file.zip" -o "$WIN_DOWNLOADS/file.zip"
```

下载前应确认 URL、文件名和目标目录；不要覆盖同名文件，除非用户明确同意。

### WSL 与 Windows 目录复制

从 Windows 下载目录复制到 WSL：

```bash
cp "$WIN_DOWNLOADS/file.zip" ~/ 
```

从 WSL 复制到 Windows 下载目录：

```bash
cp ./output.img "$WIN_DOWNLOADS/"
```

大文件复制后可执行：

```bash
sync
```

## C. 判断是否需要 usbipd-win

仅当用户需要 Linux 内核直接操作 USB 设备（例如原始块设备访问、分区检查、Linux 文件系统工具或特定 USB 工具）时，使用 USB/IP 直通。

### Windows 检查 usbipd

在管理员 PowerShell 执行：

```powershell
usbipd --version
usbipd list
```

若 `usbipd` 不存在，使用 winget 安装：

```powershell
winget install --interactive --exact --id dorssel.usbipd-win --source winget
```

如果 winget 的 msstore 源出现证书错误，明确指定 `--source winget`。也可从官方 Releases 页面下载 MSI：

https://github.com/dorssel/usbipd-win/releases

安装后重新打开 PowerShell，再运行 `usbipd --version`。

### 识别正确设备

执行：

```powershell
usbipd list
```

根据设备名称、VID:PID、插拔行为确认目标设备的 BUSID。不要仅凭“USB 大容量存储设备”字样猜测；读卡器可能显示为 Card Reader，且需插入 SD/TF 卡后才会出现存储介质。

示例：

```text
BUSID  VID:PID    DEVICE
3-1    05e3:0749  USB 大容量存储设备
```

不要误选鼠标接收器、USB 串口（例如 CH340）、安全认证设备或其他外设。

### 绑定并连接

管理员 PowerShell：

```powershell
usbipd bind --busid 3-1
usbipd attach --wsl --busid 3-1
```

将 `3-1` 替换为实际 BUSID。

若提示 USBPcap 过滤驱动与 usbipd 不兼容，只有在确认目标 BUSID 正确后才使用：

```powershell
usbipd bind --busid 3-1 --force
usbipd attach --wsl --busid 3-1
```

## D. 在 WSL 中识别 USB 磁盘

连接后执行：

```bash
lsusb
dmesg | tail -80
lsblk -o NAME,MAJ:MIN,SIZE,TYPE,FSTYPE,LABEL,MODEL,TRAN,MOUNTPOINT
sudo fdisk -l
```

注意：部分旧版 `lsblk` 不支持 `MOUNTPOINTS` 复数列，使用 `MOUNTPOINT` 单数列。

成功识别 USB 大容量存储设备时，内核日志通常会出现：

```text
usb-storage ... USB Mass Storage device detected
scsi host...: usb-storage ...
Direct-Access ...
[s dX] ...
[s dX] ... GB
sdX: sdX1
```

然后 `lsblk` 应出现类似：

```text
sdf       14.9G disk
└─sdf1    14.9G part
```

这里的 `sdf` / `sdf1` 只是示例，必须以当前实际输出为准。

### 若 lsusb 能看到设备但 lsblk 没有新磁盘

检查：

```bash
lsmod | grep -E 'usb_storage|uas'
grep -E 'usb-storage|uas|scsi|sd ' <(dmesg | tail -120)
```

可尝试加载模块：

```bash
sudo modprobe usb-storage
sudo modprobe uas
```

然后在 Windows 侧 detach/attach 一次，再检查 `dmesg` 和 `lsblk`。

如果日志显示 `Media removed`，但另一个 LUN 出现容量，可能是多槽读卡器：一个 LUN 对应空卡槽，另一个 LUN 对应已插入的存储卡。以实际容量和分区为准。

## E. 挂载 U 盘分区

先检查分区和文件系统：

```bash
lsblk -f
sudo blkid
```

创建挂载点：

```bash
sudo mkdir -p /mnt/usb
```

### exFAT

Ubuntu 20.04 可能需要安装工具：

```bash
sudo apt update
sudo apt install -y exfatprogs
```

若内核没有原生 exFAT 支持但系统安装了 FUSE exFAT，可使用：

```bash
sudo apt install -y exfat-fuse
sudo mount -t exfat /dev/sdX1 /mnt/usb
```

将 `/dev/sdX1` 替换为已确认的分区。FUSE 方式可能输出：

```text
FUSE exfat 1.3.0
```

该行表示 FUSE exFAT 正在工作；还需用 `df` 确认挂载结果。

### FAT32

```bash
sudo mount -t vfat /dev/sdX1 /mnt/usb
```

### NTFS

优先根据当前内核支持情况选择 `ntfs3` 或 `ntfs-3g`：

```bash
sudo mount -t ntfs3 /dev/sdX1 /mnt/usb
```

若不支持：

```bash
sudo apt install -y ntfs-3g
sudo mount -t ntfs-3g /dev/sdX1 /mnt/usb
```

### ext4

```bash
sudo mount -t ext4 /dev/sdX1 /mnt/usb
```

### 验证

```bash
df -hT /mnt/usb
mount | grep '/mnt/usb'
ls -lah /mnt/usb
```

只有验证挂载点确实对应目标分区后，才读写文件。

## F. exFAT 异常卸载警告

如果挂载时出现：

```text
WARN: volume was not unmounted cleanly.
```

说明上次可能没有安全卸载，不能简单视为无害提示。

建议流程：

1. 若已挂载，先将重要数据复制到其他安全位置。
2. 停止所有对 U 盘的读写。
3. 正常卸载：

```bash
sync
sudo umount /mnt/usb
```

4. 只读检查文件系统：

```bash
sudo fsck.exfat -n /dev/sdX1
```

5. 只有在备份完成且检查确认需要修复后，才考虑修复选项。先查看本机工具帮助：

```bash
fsck.exfat --help
```

不要在挂载状态下运行 fsck，也不要未经确认使用自动修复参数。

## G. 从 WSL 向 U 盘复制文件

确认挂载成功后：

```bash
cp ./file.img /mnt/usb/
sync
```

复制大文件后检查：

```bash
ls -lh /mnt/usb/file.img
```

可进一步比较哈希：

```bash
sha256sum ./file.img
sha256sum /mnt/usb/file.img
```

两个 SHA256 值一致才表示文件内容一致。

## H. 安全卸载与断开

先关闭所有位于 `/mnt/usb` 的 shell 当前目录、文件管理器和程序，停止后台写入。

在 WSL 执行：

```bash
sync
sudo umount /mnt/usb
```

确认卸载：

```bash
findmnt /mnt/usb
```

无输出通常表示已卸载。

然后在 Windows 管理员 PowerShell 执行：

```powershell
usbipd detach --busid 3-1
```

BUSID 以实际连接设备为准。之后可用 `usbipd list` 检查状态。

## I. 故障排查速查表

| 现象 | 可能原因 | 处理 |
|---|---|---|
| `usbipd` 无法识别 | 未安装或 PATH 未刷新 | 安装 usbipd-win，重开 PowerShell |
| winget 报 msstore 证书错误 | msstore 源校验失败 | 指定 `--source winget` |
| USBPcap incompatible | USBPcap 过滤驱动冲突 | 确认设备后 `bind --force` |
| `lsusb` 能看到但 `lsblk` 没有 | 存储驱动未加载、读卡器空槽或设备枚举异常 | 检查 dmesg、modprobe、卡是否插入 |
| `unknown filesystem type 'exfat'` | 缺少 exFAT 内核或 FUSE 支持 | 安装 exfatprogs / exfat-fuse，检查内核 |
| exFAT dirty warning | 上次未安全卸载 | 备份、卸载、`fsck.exfat -n` |
| USB disconnect / connection closed | USB/IP 会话断开 | 检查 Windows 设备、线缆、供电及 attach 状态 |
| `lsblk` 不支持 `MOUNTPOINTS` | util-linux 版本较旧 | 改用 `MOUNTPOINT` |

## J. 交互执行规范

每次处理用户设备时，按阶段推进，不要一次性执行高风险操作：

1. 先问清用户是要访问 Windows 盘符，还是要 USB/IP 直通。
2. 让用户提供 `usbipd list` 或 Windows 盘符信息。
3. 确认目标设备 BUSID 后才 bind/attach。
4. 让用户提供 `lsblk`、`blkid` 或 `fdisk -l`，确定磁盘和分区。
5. 确定文件系统后再给出挂载命令。
6. 验证挂载后再提供复制命令。
7. 最后指导 `sync`、`umount` 和 `usbipd detach`。

如果设备标识不明确、出现多个相似磁盘、或容量与预期不符，停止并要求用户确认，不能猜测设备名。
