# Nav Linux 1.0 (r13.1-45-systemd)

Independent Linux From Scratch (LFS r13.1-45-systemd) distribution for `x86_64`.

## Specifications

* Architecture: `x86_64` (UEFI & Legacy BIOS)
* Kernel: `7.3.6-navlinux`
* Init: `systemd`
* ISO Size: 401 MB (`xz` SquashFS + OverlayFS)
* SHA-256: `17bdec7b5e0096782264bb2ffae10e10df97244c251fa2a34e6903c4d07e24b5`

## Included Tools

* `navfetch`: System info and hardware summary CLI.
* `nav-wifi`: Wireless connection manager (`wpa_supplicant` + `systemd-networkd`).

## Installation

Nav Linux does not include an automated installer. Install it manually from the Live ISO shell (`root@naviso:~#`).

### 1. Flash the ISO

* **Rufus (Windows):** Select your USB drive and `navlinux-r13.1-live-x86_64.iso`, click **START**, and choose **Write in DD Image mode**.
* **Linux (`dd`):** Replace `/dev/sdX` with your USB device:
  ```bash
  sudo dd if=navlinux-r13.1-live-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
  ```

Boot the target machine from the USB drive.

### 2. Partition and Format

Run `lsblk` to check your target disk, then partition it with `cfdisk /dev/sdX`:

* **UEFI:**
  1. EFI System Partition: `512M`, type `EFI System` (skip if reusing an existing EFI partition).
  2. Root Partition: remaining space, type `Linux filesystem`.
* **Legacy BIOS:**
  1. Root Partition: desired space, type `Linux filesystem`.

Format the partitions (`sdXY` = root, `sdXZ` = new EFI):

```bash
mkfs.ext4 /dev/sdXY

# Only if you created a new EFI partition:
mkfs.fat -F32 /dev/sdXZ
```

### 3. Extract the System

```bash
mount /dev/sdXY /mnt
unsquashfs -f -d /mnt /run/live/medium/live/filesystem.squashfs
```

### 4. Copy Kernel and Configure `/etc/fstab`

```bash
mkdir -p /mnt/boot
cp /run/live/medium/boot/vmlinuz /mnt/boot/vmlinuz-7.3.6-navlinux
blkid /dev/sdXY
```

Write `/mnt/etc/fstab` using the `UUID` from `blkid`:

```bash
cat << 'EOF' > /mnt/etc/fstab
UUID=<YOUR-ROOT-UUID>  /  ext4  defaults  1  1
EOF
```

### 5. Chroot and Install GRUB

```bash
mount --bind /dev /mnt/dev
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /run /mnt/run
chroot /mnt /bin/bash
```

Run the GRUB commands matching your firmware:

* **UEFI** (`--removable` writes to `/EFI/BOOT/BOOTX64.EFI` without requiring `efibootmgr`):
  ```bash
  mkdir -p /boot/efi
  mount /dev/sdXZ /boot/efi
  grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=NavLinux --removable
  grub-mkconfig -o /boot/grub/grub.cfg
  ```

* **Legacy BIOS** (use the disk `/dev/sdX`, not a partition):
  ```bash
  grub-install /dev/sdX
  grub-mkconfig -o /boot/grub/grub.cfg
  ```

### 6. Reboot

```bash
exit
umount -R /mnt
reboot
```

Unplug the USB drive during reboot.

## Known Limitations

* **Wi-Fi:** Works on standard 2.4 GHz routers (WPA/WPA2-PSK). Older Realtek chips (`rtl8188ee`) can fail to connect to modern mobile hotspots using strict CCMP-only/PMF beacons. Use a router, Ethernet, or USB tethering (`rndis_host` / `cdc_ether`) as a workaround.

## Contact

* Telegram: `@navrayze404`
