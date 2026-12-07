# Nav Linux 1.0 (r13.1-45-systemd)

A minimalist, independent Linux From Scratch (LFS r13.1-45-systemd) distribution built from the ground up for `x86_64`. Designed for low overhead and direct system control without unnecessary abstractions.

---

## Specifications

* **Architecture:** `x86_64` (Hybrid UEFI & Legacy BIOS)
* **Kernel:** `7.3.6-navlinux`
* **Init System:** `systemd`
* **ISO Size:** 401 MB (`xz`-compressed SquashFS + OverlayFS)
* **SHA-256:** `17bdec7b5e0096782264bb2ffae10e10df97244c251fa2a34e6903c4d07e24b5`

---

## Included Utilities

* `navfetch` — Lightweight CLI system diagnostics and hardware summary tool.
* `nav-wifi` — Interactive wireless network manager (`wpa_supplicant` + `systemd-networkd`).

---

## Installation Guide

Nav Linux ships as a Live ISO without a graphical installer. Installing to an internal drive is performed directly from the Live environment shell.

### 1. Create a Bootable USB

* **Windows (Rufus):** Select the USB drive and `navlinux-r13.1-live-x86_64.iso`, click **START**, and choose **Write in DD Image mode** when prompted.
* **Linux (`dd`):** Replace `/dev/sdX` with your target USB drive:
  ```bash
  sudo dd if=navlinux-r13.1-live-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
  ```

Boot the target machine from the USB drive via your firmware boot menu to reach the `root@naviso:~#` prompt.

### 2. Partition and Format the Target Drive

Identify your target disk with `lsblk`, then create the required partitions using `cfdisk /dev/sdX`:

* **UEFI Systems:**
  1. EFI System Partition: at least `256M`, type `EFI System` (skip if dual-booting and reusing an existing EFI partition).
  2. Root Partition: remaining space, type `Linux filesystem`.
* **Legacy BIOS Systems:**
  1. Root Partition: full or desired space, type `Linux filesystem`.

Format the new partitions (replace `sdXY` with your root partition, and `sdXZ` with your new EFI partition if created):

```bash
mkfs.ext4 /dev/sdXY

# Run only if you created a new EFI partition:
mkfs.fat -F32 /dev/sdXZ
```

### 3. Extract the Root Filesystem

Mount the target root partition and extract the compressed SquashFS image from the live medium:

```bash
mount /dev/sdXY /mnt
unsquashfs -f -d /mnt /run/live/medium/live/filesystem.squashfs
```

### 4. Copy Kernel and Configure `/etc/fstab`

Copy the kernel binary from the live medium to the target `/boot` directory and inspect the root partition UUID:

```bash
mkdir -p /mnt/boot
cp /run/live/medium/boot/vmlinuz /mnt/boot/vmlinuz-7.3.6-navlinux
blkid /dev/sdXY
```

Create `/mnt/etc/fstab` using the `UUID` returned by `blkid` (add entries for your EFI partition or swap if applicable):

```bash
cat << 'EOF' > /mnt/etc/fstab
UUID=<YOUR-ROOT-UUID>  /  ext4  defaults  1  1
EOF
```

### 5. Chroot and Install GRUB

Bind the virtual filesystems and enter the installed system environment:

```bash
mount --bind /dev /mnt/dev
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /run /mnt/run
chroot /mnt /bin/bash
```

Install GRUB according to your system firmware:

* **UEFI:**
  ```bash
  mkdir -p /boot/efi
  mount /dev/sdXZ /boot/efi
  grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=NavLinux
  grub-mkconfig -o /boot/grub/grub.cfg
  ```

* **Legacy BIOS** (target the whole disk `/dev/sdX`, not a partition number):
  ```bash
  grub-install /dev/sdX
  grub-mkconfig -o /boot/grub/grub.cfg
  ```

### 6. Reboot into Nav Linux

Exit the chroot environment, unmount all filesystems, and reboot:

```bash
exit
umount -R /mnt
reboot
```

Remove the USB installation media during reboot.

---

## Known Limitations

* **Wi-Fi Compatibility:** Verified working on standard 2.4 GHz wireless routers (WPA/WPA2-PSK). Legacy Realtek adapters (`rtl8188ee`) may fail to associate with modern mobile hotspots enforcing strict CCMP-only/PMF beacons.
* **Workaround:** Use a standard wireless router, Ethernet, or USB tethering (`rndis_host` / `cdc_ether`) when sharing a mobile connection.

---

## Contact & Bug Reports

* **Telegram:** `@navrayze404`
