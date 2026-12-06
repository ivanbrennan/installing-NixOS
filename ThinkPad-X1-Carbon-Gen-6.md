## Preparation

### First impressions

System automatically starts up when plugged in.
- https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7/solutions/ht105352-how-to-turn-off-unexpected-auto-power-on-thinkpad
- BIOS > Config > Power > Power On with AC Attach: Enabled

Startup shows some diagnostics info I haven't seen before.
- https://en.wikipedia.org/wiki/Phoenix_Technologies
- BIOS > Startup > Boot Mode: Diagnostics

Fan is loud and high-pitched.
- it's the furukawa fan
  - https://www.reddit.com/r/thinkpad/comments/c7zpah/x1_carbon_6th_gen_horrible_cooling_fan_design/
- replacement: Thermal_module_Delta, YD-2
  - Part No 01YR204
  - https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7/parts/display/buy-now?linkTrack=Caps%3ABody_SearchProduct&searchType=6&keyWordSearch=PF1MVGH7
- how to replace
  - https://www.ifixit.com/Guide/ThinkPad+X1+Carbon+Fan+Replacement/66537
  - https://www.ifixit.com/Guide/Lenovo+ThinkPad+X1+Carbon+6th+Gen+Fan+Replacement/130699
  - https://youtu.be/fhmhh47HX_U
  - https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7/solutions/ht510695-removal-and-replacement-videos-thinkpad-x1-carbon-gen-5-20hq-20hr-20k3-20k4-and-thinkpad-x1-carbon-gen-6-20kg-20kh
    - downloaded videos to doc/
  - someone replaced their fan: https://www.reddit.com/r/thinkpad/comments/c7zpah/comment/jagbs77/?utm_source=reddit&utm_medium=web2x&context=3
  - https://www.reddit.com/r/thinkpad/comments/cbnqel/x1c6_repasting_and_change_to_delta_fan/
- check what fan the gen-9 has
- see also https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_6)#Power_management/Throttling

What's this?
```
8254 Timer Clock Gating:  Auto
```
It sounds like I should leave it at "Auto", leave startup setting at "UEFI Only", and leave "CSM Support: No"

What's this?
```
Thunderbolt BIOS Assist Mode: Disabled
```
- this says you should leave it disabled: https://forums.lenovo.com/t5/Other-Linux-Discussions/Thunderbolt-BIOS-Assist-Mode-clearification-needed/m-p/4559399?page=1
- this says the opposite: https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_6)#BIOS_configurations

Note for later:
```
Intel (R) AMT Control: Enabled
```
I'll want to disable that, and eventually disable it permanently.

I'll also want to adjust the System Time to be UTC.
https://tldp.org/HOWTO/TimePrecision-HOWTO/set.html

Should I disable Computrace?

Can I install a camera shutter?
No need; it's not as easy to recognize or use as the shutter on the gen 9, but it does actually have a shutter already.

### Lenovo docs

X1 Carbon 6th Gen - (Type 20KH, 20KG) Laptop (ThinkPad) - Type 20KH

- https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7
- https://psref.lenovo.com/
- https://psref.lenovo.com/Detail/ThinkPad/ThinkPad_X1_Carbon_6th_Gen?M=20KH002DUS
- https://forums.lenovo.com/t5/ThinkPad-X-Series-Laptops/bd-p/tp02_en

#### Arch Wiki

- https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_6)
- BIOS update methods
  - https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_6)#Manual_(fwupdmgr)
  - https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_6)#Manual_(El_Torito)

#### NixOS

- https://nixos.org/manual/nixos/stable/release-notes.html#sec-release-22.11
- https://discourse.nixos.org/t/best-laptops-for-nixos/8545/13
- https://discourse.nixos.org/t/symlink-a-kernel-device-in-nixos/4537
- https://github.com/NixOS/nixos-hardware/blob/master/lenovo/thinkpad/x1/6th-gen/default.nix
- https://github.com/LEXUGE/nixos

#### Reddit

- https://www.reddit.com/r/thinkpad/comments/12xsuer/x1_carbon_6th_gen_upgrade_list/

## Initial BIOS adjustments

```
Config > Power > Power On with AC Attach: Disabled
```

```
Startup > Boot Mode: Quick
```

### Find the Windows 10 Product Key

- Press the Windows button on the keyboard to open Start menu or Start screen.
- Search for cmd. In the search results list, right-click Command Prompt, and then select Run as Administrator.
- When you are prompted by User Account Control, select Yes.
- At the command prompt, type `wmic path softwarelicensingservice get OA3xOriginalProductKey`, and then press Enter.
- Type exit, and then press Enter to close the Command Prompt window.

misc links:
- https://www.thinkwiki.org/wiki/BIOS_Upgrade
- https://wiki.gentoo.org/wiki/Lenovo_ThinkPad_X1_Carbon_6th_generation
- https://www.reddit.com/r/thinkpad/wiki/series/x1series/

### Disable "fast startup" windows feature

- Log into windows.
- Start > Settings > System > Power & sleep > Additional power settings
- Choose what the power buttons do > Change settings that are currently unavailable
- turn off fast startup
- Save Changes

### Change Boot Priority Order

Restart, hit F1 to enter BIOS.

```
Boot
  Boot Priority Order:
    1. USB CD
    2. USB FDD
    3. NVMe0 SAMSUNG MZVLB256HAHQ-000L7
    4. Windows Boot Manager
    5. ATA HDD0
    6. USB HDD
    7. PCI LAN
        Intel(R) Gigabit 0.0.18-IPv4
        Intel(R) Gigabit 0.0.18-IPv6

  Excluded from boot priority order:
    - Other CSD
    - Other HDD
```

### NixOS Bootable USB

- https://nixos.org/manual/nixos/stable/index.html#sec-booting-from-usb
- https://nixos.org/download.html#nixos-iso

note: minimal ISO is 829M, graphical ISO is 2.2G

Download and verify the ISO:
```sh
tmpDir="$(mktemp -d -t iso.XXXXXX)"
release="https://channels.nixos.org/nixos-22.11"
iso="latest-nixos-minimal-x86_64-linux.iso"

# Download
wget -P "$tmpDir" "${release}/${iso}" "${release}/${iso}.sha256"

# Verify
sha256sum "${tmpDir}/${iso}"
cat "${tmpDir}/${iso}.sha256"
```

Insert USB drive, ensure it's not mounted, and identify the device:
```
$ lsblk
NAME                   MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINT
sda                      8:0    1  14.8G  0 disk
└─sda1                   8:1    1  14.8G  0 part
nvme0n1                259:0    0 238.5G  0 disk
├─nvme0n1p1            259:1    0   500M  0 part  /boot
└─nvme0n1p2            259:2    0   238G  0 part
  └─root               254:0    0   238G  0 crypt
    ├─cryptedpool-swap 254:1    0     4G  0 lvm   [SWAP]
    └─cryptedpool-root 254:2    0   234G  0 lvm   /
```
Above, the device is `/dev/sda`

Erase the disk, then write the ISO to disk:
```
usb=/dev/sda

# Erase (optional)
# https://wiki.archlinux.org/title/Securely_wipe_disk
sudo fdisk -l /dev/sda
# Disk /dev/sda: 119.53 GiB, 128345702400 bytes, 250675200 sectors
# Disk model: Flash Drive
# Units: sectors of 1 * 512 = 512 bytes
# Sector size (logical/physical): 512 bytes / 512 bytes
# I/O size (minimum/optimal): 512 bytes / 512 bytes
#
# NOTE: We'll run dd using bs=4M, which means 4 * (1024 * 1024).
# The entire USB is 128345702400 bytes, so we'll want to use a
# count of 128345702400 / (4 * 1024 * 1024) = 30600.
sudo dd \
    if=/dev/zero \
    of="${usb}" \
    bs=4M \
    count=30600 \
    status=progress

# Write
sudo dd \
    if="${tmpDir}/${iso}" \
    of="${usb}" \
    bs=4M \
    conv=fsync

# Check the result
sudo fdisk -l "${usb}"
```
```
Disk /dev/sda: 119.53 GiB, 128345702400 bytes, 250675200 sectors
Disk model: Flash Drive
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x9fb6382f

Device     Boot Start     End Sectors  Size Id Type
/dev/sda1  *        0 1697791 1697792  829M  0 Empty
/dev/sda2       16128   22271    6144    3M ef EFI (FAT-12/16/32)
```

Clean up
```
rm -ri "$tmpDir"
```

## Boot ThinkPad from USB

- insert USB
- press power
- hit F12 at Lenovo screen
- select USB drive
- select default NixOS installer

Installation instructions:
https://nixos.org/manual/nixos/stable/#sec-installation

## Set nixos password

We'll be performing most of the installation remotely via SSH.
To allow an SSH login, we need to set a password for the nixos user.
```
$ passwd nixos
```

## Networking

https://nixos.org/manual/nixos/stable/index.html#sec-installation-manual-networking
```
sudo systemctl start wpa_supplicant
wpa_cli

> add_network
0
> set_network 0 ssid "myhomenetwork"
OK
> set_network 0 psk "mypassword"
OK
> set_network 0 key_mgmt WPA-PSK
OK
> enable_network 0
OK
...
<3>CTRL-EVENT-CONNECTED - Connection to...
> quit
```

Verify that sshd is running:
```
systemctl status sshd
```

Show the local IP address:
```
ip --brief address show

...
wlp4s0    UP    192.168.0.109/24
```

## SSH from other machine

```
ssh nixos@192.168.0.109
```

## Gain root privileges

```
$ sudo -i
```

## Setup hard drive
https://nixos.org/manual/nixos/stable/#sec-installation-partitioning-UEFI

### Partitions: before

```
# fdisk -l

Disk /dev/loop0: 795.88 MiB, 834539520 bytes, 1629960 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/nvme0n1: 238.47 GiB, 256060514304 bytes, 500118192 sectors
Disk model: SAMSUNG MZVLB256HAHQ-000L7
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 57693BB2-277D-4719-AA1F-471445D11DCF

Device             Start       End   Sectors   Size Type
/dev/nvme0n1p1      2048   1085439   1083392   529M Windows recovery environment
/dev/nvme0n1p2   1085440   1288191    202752    99M EFI System
/dev/nvme0n1p3   1288192   1320959     32768    16M Microsoft reserved
/dev/nvme0n1p4   1320960 498754733 497433774 237.2G Microsoft basic data
/dev/nvme0n1p5 498755584 500115455   1359872   664M Windows recovery environment


Disk /dev/sda: 119.53 GiB, 128345702400 bytes, 250675200 sectors
Disk model: Flash Drive
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x9fb6382f

Device     Boot Start     End Sectors  Size Id Type
/dev/sda1  *        0 1697791 1697792  829M  0 Empty
/dev/sda2       16128   22271    6144    3M ef EFI (FAT-12/16/32)
```

```
# gdisk /dev/nvme0n1

GPT fdisk (gdisk) version 1.0.9

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present


Found valid GPT with protective MBR; using GPT.


Command (? for help): p
Disk /dev/nvme0n1: 500118192 sectors, 238.5 GiB
Model: SAMSUNG MZVLB256HAHQ-000L7
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): 57693BB2-277D-4719-AA1F-471445D11DCF
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 500118158
Partitions will be aligned on 2048-sector boundaries
Total free space is 5567 sectors (2.7 MiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         1085439   529.0 MiB   2700  Basic data partition
   2         1085440         1288191   99.0 MiB    EF00  EFI system partition
   3         1288192         1320959   16.0 MiB    0C01  Microsoft reserved ...
   4         1320960       498754733   237.2 GiB   0700  Basic data partition
   5       498755584       500115455   664.0 MiB   2700
```

## Partitioning

We will only encrypt the Linux LVM partition as the boot process will need to
be able to read the EFI System Partition before prompting us for the encryption
key.

- https://nixos.org/manual/nixos/stable/index.html#sec-installation-partitioning-UEFI
- https://gist.github.com/martijnvermaat/76f2e24d0239470dd71050358b4d5134
- https://dzone.com/articles/nixos-native-flake-deployment-with-luks-and-lvm

Create partitions:
```
parted --script --align optimal  \
    /dev/nvme0n1 --              \
    mklabel gpt                  \
    mkpart ESP fat32 1MiB 512MiB \
    set 1 boot on                \
    name 1 boot                  \
    mkpart primary 512MiB 100%   \
    set 2 lvm on                 \
    name 2 primary
```

Check result:
```
parted /dev/nvme0n1 print
```
```
Model: SAMSUNG MZVLB256HAHQ-000L7 (nvme)
Disk /dev/nvme0n1: 256GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End    Size   File system  Name     Flags
 1      1049kB  537MB  536MB  ntfs         boot     boot, esp
 2      537MB   256GB  256GB               primary  lvm
```

Double-check
```
gdisk /dev/nvme0n1

GPT fdisk (gdisk) version 1.0.9

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): p
Disk /dev/nvme0n1: 500118192 sectors, 238.5 GiB
Model: SAMSUNG MZVLB256HAHQ-000L7
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): 360ECF38-AFD9-4CAF-9D17-6368DE816D4C
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 500118158
Partitions will be aligned on 2048-sector boundaries
Total free space is 2669 sectors (1.3 MiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         1048575   511.0 MiB   EF00  boot
   2         1048576       500117503   238.0 GiB   8E00  primary
```

Triple-check
```
fdisk /dev/nvme0n1 -l

Disk /dev/nvme0n1: 238.47 GiB, 256060514304 bytes, 500118192 sectors
Disk model: SAMSUNG MZVLB256HAHQ-000L7
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 360ECF38-AFD9-4CAF-9D17-6368DE816D4C

Device           Start       End   Sectors  Size Type
/dev/nvme0n1p1    2048   1048575   1046528  511M EFI System
/dev/nvme0n1p2 1048576 500117503 499068928  238G Linux LVM
```

### Encryption

```
cryptsetup luksFormat /dev/disk/by-partlabel/primary
cryptsetup luksOpen /dev/disk/by-partlabel/primary crypted
```

### Logical volumes

```
pvcreate /dev/mapper/crypted
vgcreate cryptedpool /dev/mapper/crypted
lvcreate --name swap --size 6GB cryptedpool
lvcreate --name root --extents '100%FREE' cryptedpool
```

### Format

```
mkfs.fat -F 32 -n boot /dev/disk/by-partlabel/boot
# mkfs.fat 4.2 (2021-01-31)
# mkfs.fat: Warning: lowercase labels might not work properly on some systems

mkfs.ext4 -L root /dev/cryptedpool/root
# mke2fs 1.46.5 (30-Dec-2021)
# Creating filesystem with 60806144 4k blocks and 15204352 inodes
# Filesystem UUID: 783f623d-f73c-4ce3-9b88-4e9b6a7505eb
# Superblock backups stored on blocks:
# 	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
# 	4096000, 7962624, 11239424, 20480000, 23887872
# 
# Allocating group tables: done
# Writing inode tables: done
# Creating journal (262144 blocks): done
# Writing superblocks and filesystem accounting information: done

mkswap -L swap /dev/cryptedpool/swap
# Setting up swapspace version 1, size = 6 GiB (6442446848 bytes)
# LABEL=swap, UUID=078f7f2d-0915-42c9-910a-2acabc1db816
```

### Mount

```
mount /dev/disk/by-label/root /mnt
mkdir -p /mnt/boot
mount /dev/disk/by-label/boot /mnt/boot
swapon /dev/cryptedpool/swap
```

## Generate NixOS configuration

### Generate

```
nixos-generate-config --root /mnt
```

### Verify hardware-configuration

```
cat /mnt/etc/nixos/hardware-configuration.nix
```

```
# Do not modify this file!  It was generated by ‘nixos-generate-config’
# and may be overwritten by future invocations.  Please make changes
# to /etc/nixos/configuration.nix instead.
{ config, lib, pkgs, modulesPath, ... }:

{
  imports =
    [ (modulesPath + "/installer/scan/not-detected.nix")
    ];

  boot.initrd.availableKernelModules = [ "xhci_pci" "nvme" "usb_storage" "sd_mod" ];
  boot.initrd.kernelModules = [ "dm-snapshot" ];
  boot.kernelModules = [ "kvm-intel" ];
  boot.extraModulePackages = [ ];

  fileSystems."/" =
    { device = "/dev/disk/by-uuid/783f623d-f73c-4ce3-9b88-4e9b6a7505eb";
      fsType = "ext4";
    };

  fileSystems."/boot" =
    { device = "/dev/disk/by-uuid/53BA-5FC7";
      fsType = "vfat";
    };

  swapDevices =
    [ { device = "/dev/disk/by-uuid/078f7f2d-0915-42c9-910a-2acabc1db816"; }
    ];

  # Enables DHCP on each ethernet and wireless interface. In case of scripted networking
  # (the default) this is the recommended approach. When using systemd-networkd it's
  # still possible to use this option, but it's recommended to use it in conjunction
  # with explicit per-interface declarations with `networking.interfaces.<interface>.useDHCP`.
  networking.useDHCP = lib.mkDefault true;
  # networking.interfaces.enp0s31f6.useDHCP = lib.mkDefault true;
  # networking.interfaces.wlp2s0.useDHCP = lib.mkDefault true;

  nixpkgs.hostPlatform = lib.mkDefault "x86_64-linux";
  powerManagement.cpuFreqGovernor = lib.mkDefault "powersave";
  hardware.cpu.intel.updateMicrocode = lib.mkDefault config.hardware.enableRedistributableFirmware;
}
```

### Edit configuration.nix

```
vim /mnt/etc/nixos/configuration.nix
```

#### luks

Write the root partition's UUID to a file.
```
blkid /dev/nvme0n1p2 \
  | grep -oP '(?<= UUID=")[^"]+(?=")' \
  > /root/uuid
```

Add `boot.initrd.luks.devices` to configuration.
```
  boot.initrd.luks.devices = {
    root = {
      device = "/dev/disk/by-uuid/<UUID here>";
      preLVM = true;
    };
  };
```

Delete the UUID file.
```
rm /root/uuid
```

#### networking

Enable NetworkManager
```
  networking.networkmanager.enable = true;
```

Enable OpenSSH daemon
```
  services.openssh.enable = true;
```

#### Set timezone

```
  time.timeZone = "America/New_York";
```

#### git, vim, wget

```
  environment.systemPackages = with pkgs; [
    git
    vim
    wget
  ];
```

#### user

Generate a hashed password for ivan
```
mkpasswd > ivanpasswd
```

Edit the users configuration
```
  users.users.ivan = {
    isNormalUser = true;
    uid = 1000;
    createHome = true;
    home = "/home/ivan";
    extraGroups = [
      "wheel"
      "networkmanager"
    ];
    hashedPassword = <contents of ivanpasswd>;
  };
  users.mutableUsers = false;
```

Remove the hashed password file
```
rm ivanpasswd
```

#### result

The resulting /mnt/etc/nixos/configuration.nix:
```
# Edit this configuration file to define what should be installed on
# your system.  Help is available in the configuration.nix(5) man page
# and in the NixOS manual (accessible by running ‘nixos-help’).

{ config, pkgs, ... }:

{
  imports =
    [ # Include the results of the hardware scan.
      ./hardware-configuration.nix
    ];

  # Use the systemd-boot EFI boot loader.
  boot.loader.systemd-boot.enable = true;
  boot.loader.efi.canTouchEfiVariables = true;

  boot.initrd.luks.devices = {
    root = {
      device = "/dev/disk/by-uuid/ef0fbbb1-f41f-4ae3-9139-1a81b12eb06a";
      preLVM = true;
    };
  };

  # networking.hostName = "nixos"; # Define your hostname.
  # Pick only one of the below networking options.
  # networking.wireless.enable = true;  # Enables wireless support via wpa_supplicant.
  networking.networkmanager.enable = true;  # Easiest to use and most distros use this by default.

  # Set your time zone.
  # time.timeZone = "America/New_York";

  # Configure network proxy if necessary
  # networking.proxy.default = "http://user:password@proxy:port/";
  # networking.proxy.noProxy = "127.0.0.1,localhost,internal.domain";

  # Select internationalisation properties.
  # i18n.defaultLocale = "en_US.UTF-8";
  # console = {
  #   font = "Lat2-Terminus16";
  #   keyMap = "us";
  #   useXkbConfig = true; # use xkbOptions in tty.
  # };

  # Enable the X11 windowing system.
  # services.xserver.enable = true;




  # Configure keymap in X11
  # services.xserver.layout = "us";
  # services.xserver.xkbOptions = {
  #   "eurosign:e";
  #   "caps:escape" # map caps to escape.
  # };

  # Enable CUPS to print documents.
  # services.printing.enable = true;

  # Enable sound.
  # sound.enable = true;
  # hardware.pulseaudio.enable = true;

  # Enable touchpad support (enabled default in most desktopManager).
  # services.xserver.libinput.enable = true;

  # Define a user account. Don't forget to set a password with ‘passwd’.
  users.users.ivan = {
    isNormalUser = true;
    uid = 1000;
    createHome = true;
    home = "/home/ivan";
    extraGroups = [
      "wheel"
      "networkmanager"
    ];
    hashedPassword = "$6$ntT1tytcnrwzcnqr$tNFU9uDoee9sFbDNBC1UH54I.dfbPdoYBQVjwGCyJzvH0C5zZULf60a9cdYQkkPbdnXFj5sEHCGq0/4u.tVwy.";
  };
  users.mutableUsers = false;

  # List packages installed in system profile. To search, run:
  # $ nix search wget
  environment.systemPackages = with pkgs; [
    git
    vim
    wget
  ];

  # Some programs need SUID wrappers, can be configured further or are
  # started in user sessions.
  # programs.mtr.enable = true;
  # programs.gnupg.agent = {
  #   enable = true;
  #   enableSSHSupport = true;
  # };

  # List services that you want to enable:

  # Enable the OpenSSH daemon.
  services.openssh.enable = true;

  # Open ports in the firewall.
  # networking.firewall.allowedTCPPorts = [ ... ];
  # networking.firewall.allowedUDPPorts = [ ... ];
  # Or disable the firewall altogether.
  # networking.firewall.enable = false;

  # Copy the NixOS configuration file and link it from the resulting system
  # (/run/current-system/configuration.nix). This is useful in case you
  # accidentally delete configuration.nix.
  # system.copySystemConfiguration = true;

  # This value determines the NixOS release from which the default
  # settings for stateful data, like file locations and database versions
  # on your system were taken. It‘s perfectly fine and recommended to leave
  # this value at the release version of the first install of this system.
  # Before changing this value read the documentation for this option
  # (e.g. man configuration.nix or on https://nixos.org/nixos/options.html).
  system.stateVersion = "22.11"; # Did you read the comment?

}
```

## Install

```
nixos-install
```

## Shut down

End the SSH session, then shut down the ThinkPad.
```
shutdown now
```

Remove USB after shutdown.

Power on.

Select default configuration at the initial screen, and log in as ivan.

Set up wifi connection:
```sh
nmcli --ask device wifi connect <TAB>
```

## sshd

```sh
ip --brief address show
```

Use `scp` to copy public key from client to server
```sh
scp ~/.ssh/id_rsa.pub ivan@<IP-ADDRESS>:id_rsa.pub
```

On server, edit /etc/nixos/configuration.nix
- add public key to `users.users.ivan.openssh.authorizedKeys.keys`
- `services.openssh.passwordAuthentication = false`
- `services.openssh.permitRootLogin = "no"`
- `services.openssh.kbdInteractiveAuthentication = false`
- extraConfig (AllowAgentForwarding, StreamLocalBindUnlink)

- https://github.com/ivanbrennan/nixbox/commit/4ed6c96e6751d16e304b9b0c32acee1222bdb206
- https://github.com/ivanbrennan/nixbox/commit/eab9cea2707bb50a3090e030eb6d441bcb993b83
- https://github.com/ivanbrennan/nixbox/commit/0539af157e1d700de3cd029e5cd8065254ebe63f
- https://github.com/ivanbrennan/nixbox/commit/7cf7d16ef922f6a0f3748d6bd8863d818b693a03

rebuild
```sh
nixos-rebuild switch
```

note this issue about possible sshd failures:
https://github.com/NixOS/nixpkgs/issues/98842

test log in from client machine:
```sh
ssh ivan@<IP-ADDRESS>
```

remove copied public key
```sh
rm id_rsa.pub
```

## Git, ssh

on physical machine, create an SSH key:
```sh
ssh-keygen -t ed25519 -a 100 -C "ivan@thinkpad6"
```

copy public key from remote machine via ssh:
```sh
ssh ivan@<IP-ADDRESS> cat .ssh/id_ed25519.pub | tr -d '\n' | xsel --clipboard
```
add ssh key to codeberg
test connection from thinkpad6
```sh
ssh -T git@codeberg.org
```
verify key in codeberg

repeat process for github, bitbucket, gitlab

## GPG

import gpg keys from encrypted usb
```sh
# Identify, unlock, and mount encrypted usb
lsblk
udisksctl unlock --block-device=/dev/sdb1
udisksctl mount --no-user-interaction --block-device=/dev/disk/by-label/usbcrypt
USBCRYPT=/run/media/ivan/usbcrypt

# Initialize ~/.gpg directory
gpg --list-keys

# Stop agent
gpgconf --kill gpg-agent

# Import keys
gpg --pinentry-mode loopback --import ${USBCRYPT}/gnupg-2/ivan.brennan.sub_priv.asc
gpg --import-ownertrust ${USBCRYPT}/gnupg-2/ownertrust.txt

# Test decryption
gpg --decrypt ${USBCRYPT}/hello.gpg.asc

# Unmount and lock encrypted usb
udisksctl unmount --block-device /dev/disk/by-label/usbcrypt
udisksctl lock --block-device /dev/sdb1
udisksctl power-off --block-device /dev/sdb1
```

## pass

```sh
PASS_REMOTE_URL=  # e.g. git@example.com:user/repo.git
git clone $PASS_REMOTE_URL $HOME/.password-store

# Test
pass show github
```

## hostname

update hostname in /etc/nixos/configuration.nix
```
networking.hostName = "thinkpad6";
```
rebuild and switch

## nixos-config with git

```sh
sudo -i

# Move current config to a backup location
mkdir /root/backup-nixos-configuration
mv /etc/nixos/{configuration.nix,hardware-configuration.nix} \
    /root/backup-nixos-configuration/

# Clone config
cd /etc/nixos
GIT_SSH_COMMAND='ssh -i /home/ivan/.ssh/id_ed25519 -o IdentitiesOnly=yes' \
    git clone git@codeberg.org:ivanbrennan/nixos-config.git /etc/nixos/
git config user.email "ivan.brennan@gmail.com"
git config user.name "ivanbrennan"

# Commit current config on a branch
git checkout -b thinkpad-x1-carbon-gen-6
mkdir machines/thinkpad6
cp /root/backup-nixos-configuration/{configuration,hardware-configuration}.nix machines/thinkpad6/
git add machines/thinkpad6
git commit -m 'machines/thinkpad6: init'

git mv machines/thinkpad6/{configuration,default}.nix
vim machines/thinkpad6/*.nix
git commit
GIT_SSH_COMMAND='ssh -i /home/ivan/.ssh/id_ed25519 -o IdentitiesOnly=yes' \
    git push -u origin thinkpad-x1-carbon-gen-6
exit
```

## Copy private files

From source machine (thinkpad9)
```sh
sudo rsync -avz --no-links --ignore-existing --exclude='.git/' /etc/nixos ivan@192.168.0.110:
```

On destination machine (thinkpad6)
```sh
sudo -i
chown -R root:root /home/ivan/nixos
rsync --dry-run -avvz --no-links --ignore-existing --exclude='.git/' /home/ivan/nixos /etc
rsync -avz --no-links --ignore-existing --exclude='.git/' /home/ivan/nixos /etc
```

## link, channel update, rebuild, reboot
```sh
sudo -i
cd /etc/nixos
nix-shell -p gnumake --run make
nixos-rebuild switch
rm -ri /root/backup-nixos-configuration
rm -rf /home/ivan/nixos
exit

reboot
```

## check error logs

```sh
journalctl --boot --priority err
```

# configure "all" remote, merge nixos-config, push
```
sudo -i
cd /etc/nixos

git remote add all git@codeberg.org:ivanbrennan/nixos-config.git
git remote set-url --add --push all git@codeberg.org:ivanbrennan/nixos-config.git
git remote set-url --add --push all git@github.com:ivanbrennan/nixbox.git
git remote set-url --add --push all git@bitbucket.org:ivanbrennan/nixbox.git

git checkout master
GIT_SSH_COMMAND='ssh -i /home/ivan/.ssh/id_ed25519 -o IdentitiesOnly=yes' \
    git pull origin master
git merge thinkpad-x1-carbon-gen-6
GIT_SSH_COMMAND='ssh -i /home/ivan/.ssh/id_ed25519 -o IdentitiesOnly=yes' \
    git push --verbose origin
GIT_SSH_COMMAND='ssh -i /home/ivan/.ssh/id_ed25519 -o IdentitiesOnly=yes' \
    git push --verbose all
git branch -d thinkpad-x1-carbon-gen-6
```

## Copy ~/.local/bin

From source machine (thinkpad9)
```sh
rsync -avz ~/.local/bin ivan@192.168.0.110:.local
```

## On thinkpad6

From this point on, it makes more sense to work from the physical thinkpad6 machine,
and ssh into thinkpad9 in order to reference/edit these notes.

## clean up /ivan/.ssh/known_hosts

```sh
ssh-keygen -R codeberg.org
ssh-keygen -R github.com
ssh-keygen -R bitbucket.org
ssh-keygen -R gitlab.com
ssh -T git@codeberg.org
ssh -T git@github.com
ssh -T git@bitbucket.org
ssh -T git@gitlab.com
```

## clean up /root/.ssh/known_hosts

```sh
sudo -i

cd /etc/nixos
git pull origin master
nixos-rebuild switch

ssh-keygen -R codeberg.org
ssh -T git@codeberg.org
```

## startup messages

```
EFI stub: Loaded initrd from LINUX_EFI_INITRD_MEDIA_GUID device path
EFI stub: Measured initrd data into PCR 9
```

## fix time

```
timedatectl set-timezone America/New_York
```

BIOS appears to show UTC time now, so leave it as is.

## UEFI BIOS updates

Adjust BIOS setting to allow downgrading to older BIOS (in case I end having to undo the upgrade)
- Security
  - UEFI BIOS Update Option
    - Secure RollBack Prevention: Disabled

The version that's currently installed is N23ET82W (1.57)
- https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7/downloads/ds502281-bios-update-utility-bootable-cd-for-windows-10-64-bit-linux-thinkpad-x1-carbon-type-20kh-20kg
- https://download.lenovo.com/pccbbs/mobiles/n23ur35w.iso
- https://download.lenovo.com/pccbbs/mobiles/n23ur35w.txt

> Download and install the latest UEFI BIOS update package by one of the following methods:
> * Go to https://pcsupport.lenovo.com and select the entry for your computer.
>   Then, follow the on-screen instructions to download and install the latest UEFI
>   BIOS update package

- https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus
- https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7/downloads/driver-list/component?name=BIOS%2FUEFI
- https://download.lenovo.com/pccbbs/mobiles/n23ur37w.iso
- https://download.lenovo.com/pccbbs/mobiles/n23ur37w.txt
- https://www.cyberciti.biz/faq/update-lenovo-bios-from-linux-usb-stick-pen/
- https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_6)#Manual_(El_Torito)

```sh
cd firmware
nix-shell -p geteltorito
geteltorito -o n23ur37w.img n23ur37w.iso
```

Insert USB drive, verify it's device name (in this case `/dev/sda`)
```sh
sudo fdisk -l /dev/sda
#
# Disk /dev/sda: 119.53 GiB, 128345702400 bytes, 250675200 sectors
# Disk model: Flash Drive
# Units: sectors of 1 * 512 = 512 bytes
# Sector size (logical/physical): 512 bytes / 512 bytes
# I/O size (minimum/optimal): 512 bytes / 512 bytes
# ...
#
# NOTE: We'll run dd using bs=4M, which means 4 * (1024 * 1024).
# The entire USB is 128345702400 bytes, so we'll want to use a
# count of 128345702400 / (4 * 1024 * 1024) = 30600.
sudo dd \
    if=/dev/zero \
    of=/dev/sda \
    bs=4M \
    count=30600 \
    status=progress

sudo dd if=n23ur37w.img of=/dev/sda bs=512K
```
Remove USB drive

Shut down the gen 6 machine
```sh
sudo shutdown now
```

- Ensure AC adapter is connected.
- Insert USB into gen 6 machine.
- Power on, interrupt boot process with F12 to enter Boot Menu.
- Select USB
- Follow on-screen instructions carefully.
- Note: The machine automatically reboots a couple times during this process. Let it do its thing, don't interrupt it.
- It will eventually reboot into linux as per normal. Log in to prove that you still can, then finally shut down.
- Remove USB and power on.

- Reboot again and interrupt with F1 to go to BIOS settings.
- Re-enable Secure RollBack Prevention:
```
- Security
  - UEFI BIOS Update Option
    - Secure RollBack Prevention: Enabled
```

## SSD firmware updater

There's a firmware updater available for some Intel SSD models (supported models listed in the README at https://download.lenovo.com/pccbbs/mobiles/isful03.txt).

It looks like I don't have an Intel SSD, but rather a Samsung SSD.
```sh
sudo nvme list /dev/nvme0n1 --output-format=json
# {
#   "Devices":[
#     {
#       "NameSpace":1,
#       "DevicePath":"/dev/nvme0n1",
#       "GenericPath":"/dev/ng0n1",
#       "Firmware":"1L2QEXD7",
#       "ModelNumber":"SAMSUNG MZVLB256HAHQ-000L7",
#       "SerialNumber":"S41GNX1M169234",
#       "UsedBytes":55218167808,
#       "MaximumLBA":500118192,
#       "PhysicalSize":256060514304,
#       "SectorSize":512
#     }
#   ]
# }
```

https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-6th-gen-type-20kh-20kg/20kh/20kh002dus/pf1mvgh7/downloads/ds545014-intel-ssd-firmware-updater-for-linux-os-thinkpad?category=Storage
https://wiki.archlinux.org/title/Solid_state_drive/NVMe

## disable Intel AMT

- https://github.com/mjg59/mei-amt-check/
- I disabled AMT in BIOS. Things appear stable so far, but I'll give it a couple days to be safe before I perminantly disable it.

## timedatectl

```sh
timedatectl set-timezone America/New_York
```

## adjust device settings

Change `boot.initrd.luks.devices.root.device` to `"/dev/disk/by-partlabel/primary"`

Set `boot.initrd.luks.devices.root.bypassWorkqueues` to `true`

## thermal throttling?

https://github.com/erpalma/throttled
```
services.thermald.enable = true
```

## todo

nixos hardware
enableAllRedistributableFirmware?
enableAllFirmware?
(bluetooth)

disable intel amt permanently

display scaling?
- https://unix.stackexchange.com/a/596888/47044
- https://unix.stackexchange.com/questions/596894/how-does-linuxs-display-work
- https://wiki.archlinux.org/title/HiDPI
- https://unix.stackexchange.com/questions/596765/is-x-dpi-dot-per-inch-setting-just-meant-for-text-scaling

## LUKS key-size

Sounds like it would have been better to setup the encrypted disk using a key-size parameter of 512, i.e.
```sh
cryptsetup luksFormat --key-size 512 /dev/disk/by-partlabel/primary
```
https://wiki.gentoo.org/wiki/Full_Disk_Encryption_From_Scratch_Simplified
https://wiki.archlinux.org/title/dm-crypt/Device_encryption
https://infosecwriteups.com/how-luks-works-with-full-disk-encryption-in-linux-6452ad1a42e8

## repartition?

```sh
sgdisk --zap-all /dev/nvme0n1
```

Not necessary, but next time I might consider using `wipefs` to remove signatures prior to repartitioning.
https://unix.stackexchange.com/a/746463/47044

## powertop

## wishlist

6th gen X1 carbon in excellent condition, with:
- delta fan
- camera shutter
- i7 chip
- 16GB ram
- matte screen
