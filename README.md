# SpeedFace V4L Firmware Backup

Full NAND partition backup from a ZKTeco SpeedFace V4L (Hisilicon
Hi3516DV300/Hi3516CV500 access-control terminal), captured 2026-08-26
from a fully booted, working device after recovering it from a UBIFS
rootfs corruption (see [zkteco-speedface-v4l-doom](https://github.com/S7ruc7ureV01d/zkteco-speedface-v4l-doom)
for the story of how that happened and how it was fixed).

This is a **known-good reference image** — use it to restore a unit
that's ended up in the same kind of broken state (UBIFS corruption
after a bad bootarg edit or interrupted write), or just to have a
backup before experimenting on your own device.

## Which release to use

Two releases are available, identical except for one thing:

- **[v1.1](../../releases/tag/v1.1)** (recommended) — the root/zkteco
  account password is already changed to `make.believe`. Flash this
  if you just want a working device without a manual `/etc/shadow`
  edit afterward — **change that password again once you're in**,
  it's a public default now that this repo exists.
- **[v1.0](../../releases/tag/v1.0)** — the original as-captured dump,
  stock ZKTeco default credentials (unknown/not recovered — see the
  companion [zkteco-speedface-v4l-doom](https://github.com/S7ruc7ureV01d/zkteco-speedface-v4l-doom)
  repo for how this device's password was originally set from a root
  shell, since the real stock password was never recovered).

`boot`/`kernel`/`logo` are byte-identical between the two releases;
only `rootfs` (`/etc/shadow`) and `userdata` (live app state — logs,
databases — differs incidentally between any two captures) differ.

## What's here

Raw MTD partition dumps, taken via `/dev/mtd0`–`/dev/mtd4` from a live
root shell with the partition table below active. Attached as
[release assets](../../releases) rather than committed to git, since
`mtd4_userdata.bin` alone is ~440MB.

| File                | Size  | Partition  | Type                              |
|---------------------|-------|------------|------------------------------------|
| `mtd0_boot.bin`     | 1MB   | `boot`     | U-Boot + environment               |
| `mtd1_kernel.bin`   | 5MB   | `kernel`   | Linux kernel uImage (4.9.37)       |
| `mtd2_rootfs.bin`   | 64MB  | `rootfs`   | UBI volume `ubifs` — root filesystem |
| `mtd3_logo.bin`     | 1MB   | `logo`     | Boot logo JPEG                     |
| `mtd4_userdata.bin` | 440MB | `userdata` | UBI volume `userdata` — app, biometric DB, wav files |

Verify integrity after download with:

```sh
md5sum -c CHECKSUMS.md5
```

## Partition layout

```
boot     0x000000-0x100000    (1MB)
kernel   0x100000-0x600000    (5MB)
rootfs   0x600000-0x4600000   (64MB,  UBI volume name "ubifs")
logo     0x4600000-0x4700000  (1MB)
userdata 0x4700000-0x1ff00000 (440MB, UBI volume name "userdata")
```

Kernel command line used by this device (also embedded in `boot`'s
saved environment):

```
mem=256M clk_ignore_unused ubi.mtd=2 root=ubi0:ubifs rw rootfstype=ubifs
mtdparts=hinand:1M(boot),5M(kernel),64M(rootfs),1M(logo),440M(userdata)
lcd=6040 rotate=180 hw=1 console=ttyAMA0,115200
```

## Getting a root shell to restore from

You need a USB-to-TTL serial adapter wired to the board's UART header
(115200 8N1) and physical access to interrupt U-Boot at power-on. Open
a serial console (`picocom -b 115200 /dev/ttyUSB0`), power-cycle the
board, and press any key during the "Hit any key to stop autoboot"
countdown.

At the `hisilicon #` prompt, boot straight into a root shell with no
init scripts (no app, no network, no watchdog) by overriding
`bootargs` for this boot only — **do not `saveenv`** unless you mean
to make it permanent:

```
setenv bootargs 'mem=256M clk_ignore_unused ubi.mtd=2 root=ubi0:ubifs rw rootfstype=ubifs mtdparts=hinand:1M(boot),5M(kernel),64M(rootfs),1M(logo),440M(userdata) lcd=6040 rotate=180 hw=1 console=ttyAMA0,115200 init=/bin/sh'
nand read 0x82000000 0x100000 0x500000
bootm 0x82000000
```

This drops you straight to a `#` shell as PID 1. From there, bring up
networking so you can transfer files over the LAN instead of the slow
serial line:

```sh
ifconfig eth0 <some-ip>/24 up
```

(No DHCP client runs in this minimal environment — pick a static IP
on the same subnet as the machine you're transferring files from.)

## Restoring `rootfs` or `userdata` (the common case)

If what broke is UBIFS corruption — the failure mode this backup was
taken to recover from — restore the affected UBI volume from Linux
userspace, which handles bad-block-aware erasing/writing for you
(`ubiattach`, `ubiupdatevol` are present in this device's busybox
build; raw `nandwrite`/`nanddump` are also available but UBI-aware
tools are the right choice for these two partitions specifically):

```sh
# get the image onto the device, e.g. via a mounted USB stick,
# or nc/wget if you brought up networking above

ubiattach /dev/ubi_ctrl -m 2          # rootfs is mtd2
ubiupdatevol /dev/ubi0_0 mtd2_rootfs.bin
ubidetach -d 0

ubiattach /dev/ubi_ctrl -m 4          # userdata is mtd4
ubiupdatevol /dev/ubi1_0 mtd4_userdata.bin
ubidetach -d 1

sync
```

`ubiupdatevol` erases and rewrites the whole volume in one atomic-ish
operation and is safe to re-run if interrupted (it invalidates the
volume until the write completes). This is a much simpler and safer
path than what was actually used to fix the original corruption in
this project (a hand-built `mkfs.ubifs`+`ubinize` image matching exact
device geometry) — restoring a known-good full image is far less
fiddly than rebuilding one from scratch.

## Restoring `boot`, `kernel`, or `logo` (rare, higher risk)

These are raw (non-UBI) MTD partitions. If your device still gets to
a working U-Boot prompt, you almost certainly don't need to touch
`boot` or `kernel` — the failure mode this backup addresses is rootfs
corruption, not bootloader/kernel corruption. Only restore these if
you've independently confirmed they're the actual problem.

If you do need to, the safer route is from the U-Boot console itself
(not from a running Linux, which lacks a raw-erase tool in this
device's busybox build): load the image via `tftpboot`, then
`nand erase` + `nand write.trimffs` at the matching offset from the
partition table above. Get the exact syntax right for your U-Boot
build before running this — a bad write to `boot` can leave the board
unable to reach U-Boot at all, at which point recovery needs a SPI/NOR
programmer or JTAG, not this guide.

## A note on what's in here

This backup includes ZKTeco's and Hisilicon's proprietary application
and SDK binaries (the face-recognition app, MiniGUI, vendor media
libraries) as shipped on the device — none of that is authored by
this project. It's published here as a personal backup / bricked-unit
recovery aid, not as a claim of rights over that software. If you're
the copyright holder and have concerns about this, please open an
issue.

## Credentials

Both releases ship with a `root`/`zkteco` account whose password hash
is baked into the image's `rootfs`. **v1.1's password is `make.believe`
— change it after restoring**, from the same rescue root shell used
above (v1.0's original stock password was never recovered, so there's
nothing to log in with there until you set one this same way):

```sh
openssl passwd -6 -salt <any-salt> 'your-new-password'
# copy the $6$... hash it prints, then:
sed -i "s#^root:[^:]*:#root:<paste-hash-here>:#" /etc/shadow
sed -i "s#^zkteco:[^:]*:#zkteco:<paste-hash-here>:#" /etc/shadow
sync
```

SSH (dropbear, port 3718) is configured with `-w`, which blocks direct
root login regardless of password — log in as `zkteco` and `su` to
root.
