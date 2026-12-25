* [Home](https://archlinux.org/)
* [Packages](https://archlinux.org/packages/)
* [Forums](https://bbs.archlinux.org/)
* [Wiki](https://wiki.archlinux.org/)
* [GitLab](https://gitlab.archlinux.org/archlinux)
* [Security](https://security.archlinux.org/)
* [AUR](https://aur.archlinux.org/)
* [Download](https://archlinux.org/download/)

[Jump to content](#bodyContent)

[ ]

Main menu

Main menu

move to sidebar
hide

Navigation

* [Main page](/title/Main_page "Visit the main page [z]")
* [Table of contents](/title/Table_of_contents)
* [Getting involved](/title/Getting_involved "Various ways Archers can contribute to the community")
* [Wiki news](/title/ArchWiki%3ANews "The latest lowdown on the wiki")
* [Random page](/title/Special%3ARandom "Load a random page [x]")

Interaction

* [Help](/title/Category%3AHelp "Wiki navigation, reading, and editing help")
* [Contributing](/title/ArchWiki%3AContributing)
* [Recent changes](/title/Special%3ARecentChanges "A list of recent changes in the wiki [r]")
* [Recent talks](https://wiki.archlinux.org/index.php?title=Special:RecentChanges&namespace=all-discussions)
* [New pages](/title/Special%3ANewPages)
* [Statistics](/title/ArchWiki%3AStatistics)
* [Requests](/title/ArchWiki_talk%3ARequests)

[**ArchWiki**](/title/Main_page)

[Search](/title/Special%3ASearch "Search ArchWiki [f]")

Search

[ ]

Appearance

* [Create account](/index.php?title=Special:CreateAccount&returnto=Archiso "You are encouraged to create an account and log in; however, it is not mandatory")
* [Log in](/index.php?title=Special:UserLogin&returnto=Archiso "You are encouraged to log in; however, it is not mandatory [o]")

[ ]

Personal tools

* [Create account](/index.php?title=Special:CreateAccount&returnto=Archiso "You are encouraged to create an account and log in; however, it is not mandatory")
* [Log in](/index.php?title=Special:UserLogin&returnto=Archiso "You are encouraged to log in; however, it is not mandatory [o]")

## Contents

move to sidebar
hide

* Beginning
* [1
  Installation](#Installation)
* [2
  Prepare a custom profile](#Prepare_a_custom_profile)

  Toggle Prepare a custom profile subsection
  + [2.1
    Profile structure](#Profile_structure)
  + [2.2
    Selecting packages](#Selecting_packages)
    - [2.2.1
      Custom local repository](#Custom_local_repository)
    - [2.2.2
      Packages from multilib](#Packages_from_multilib)
  + [2.3
    Adding files to image](#Adding_files_to_image)
  + [2.4
    Adding repositories to the image](#Adding_repositories_to_the_image)
    - [2.4.1
      ArchZFS example](#ArchZFS_example)
  + [2.5
    Kernel](#Kernel)
  + [2.6
    Boot loader](#Boot_loader)
    - [2.6.1
      UEFI Secure Boot](#UEFI_Secure_Boot)
    - [2.6.2
      Adjust the size of the CoW filesystem](#Adjust_the_size_of_the_CoW_filesystem)
  + [2.7
    systemd units](#systemd_units)
    - [2.7.1
      Login manager](#Login_manager)
    - [2.7.2
      Changing automatic login](#Changing_automatic_login)
  + [2.8
    Users and passwords](#Users_and_passwords)
  + [2.9
    Keymaps](#Keymaps)
  + [2.10
    Locales](#Locales)
  + [2.11
    Changing the distribution name used in the ISO](#Changing_the_distribution_name_used_in_the_ISO)
* [3
  Build the ISO](#Build_the_ISO)

  Toggle Build the ISO subsection
  + [3.1
    Removal of work directory](#Removal_of_work_directory)
* [4
  Using the ISO](#Using_the_ISO)
* [5
  Test the ISO in QEMU](#Test_the_ISO_in_QEMU)
* [6
  Tips and tricks](#Tips_and_tricks)

  Toggle Tips and tricks subsection
  + [6.1
    Run setup commands as part of the ISO build process](#Run_setup_commands_as_part_of_the_ISO_build_process)
  + [6.2
    Prepare an ISO for an installation via SSH](#Prepare_an_ISO_for_an_installation_via_SSH)
  + [6.3
    Automatically connect to a Wi-Fi network using iwd](#Automatically_connect_to_a_Wi-Fi_network_using_iwd)
* [7
  Troubleshooting](#Troubleshooting)

  Toggle Troubleshooting subsection
  + [7.1
    Window manager freezes](#Window_manager_freezes)
* [8
  See also](#See_also)

[ ]

Toggle the table of contents

# archiso

[ ]

7 languages

* [Español](https://wiki.archlinux.org/title/Archiso_%28Espa%C3%B1ol%29 "Archiso – español")
* [Français](https://wiki.archlinux.org/title/Archiso_%28Fran%C3%A7ais%29 "Archiso – français")
* [Magyar](https://wiki.archlinux.org/title/Archiso_%28Magyar%29 "Archiso – magyar")
* [日本語](https://wiki.archlinux.jp/index.php/archiso "archiso – 日本語")
* [Português](https://wiki.archlinux.org/title/Archiso_%28Portugu%C3%AAs%29 "Archiso – português")
* [Русский](https://wiki.archlinux.org/title/Archiso_%28%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%29 "Archiso – русский")
* [中文（简体）](https://wiki.archlinuxcn.org/wiki/archiso "archiso – 中文（简体）")

* [Page](/title/Archiso "View the content page [c]")
* [Discussion](/title/Talk%3AArchiso "Discussion about the content page [t]")

[ ]
English

* [Read](/title/Archiso)
* [View source](/index.php?title=Archiso&action=edit "This page is protected.
  You can view its source [e]")
* [View history](/index.php?title=Archiso&action=history "Past revisions of this page [h]")

[ ]
Tools

Tools

move to sidebar
hide

Actions

* [Read](/title/Archiso)
* [View source](/index.php?title=Archiso&action=edit)
* [View history](/index.php?title=Archiso&action=history)

General

* [What links here](/title/Special%3AWhatLinksHere/Archiso "A list of all wiki pages that link here [j]")
* [Related changes](/title/Special%3ARecentChangesLinked/Archiso "Recent changes in pages linked from this page [k]")
* Printable version
* [Permanent link](/index.php?title=Archiso&oldid=886517 "Permanent link to this revision of this page")
* [Page information](/index.php?title=Archiso&action=info "More information about this page")

Appearance

move to sidebar
hide

From ArchWiki

Related articles

* [Offline installation](/title/Offline_installation "Offline installation")
* [Preboot Execution Environment](/title/Preboot_Execution_Environment "Preboot Execution Environment")
* [USB flash installation medium](/title/USB_flash_installation_medium "USB flash installation medium")

[Archiso](https://gitlab.archlinux.org/archlinux/archiso) is a highly-customizable tool for building Arch Linux live CD/USB ISO images, netboot artifacts and bootstrap tarballs. The [official images](https://archlinux.org/download/) are built with archiso and include [these packages](https://gitlab.archlinux.org/archlinux/archiso/-/blob/master/configs/releng/packages.x86_64). It can be used as the basis for rescue systems, Linux installers or other systems.

This article explains how to install archiso, and how to configure it to control aspects of the resulting ISO image such as included packages and files.

Technical requirements and build steps can be found in the [official project documentation](https://gitlab.archlinux.org/archlinux/archiso/-/tree/master/docs). Archiso is implemented with a number of bash scripts. The core component of archiso is the [mkarchiso(1)](https://man.archlinux.org/man/mkarchiso.1) command.

**Note** You need sufficient free RAM (likely 1 GiB or even more) to boot into the live environment, otherwise you may get a kernel panic.

## Installation

[Install](/title/Install "Install") the [archiso](https://archlinux.org/packages/?name=archiso) package.

## Prepare a custom profile

Archiso comes with two profiles, **releng** and **baseline**.

* **releng** is used to create the official monthly installation ISO. It can be used as a starting point for creating a customized ISO image.
* **baseline** is a minimal configuration, that includes only the bare minimum packages required to boot the live environment from the medium.

You can read about profiles in-depth in the archiso project's [README.profile.rst](https://gitlab.archlinux.org/archlinux/archiso/-/blob/master/docs/README.profile.rst).

To build an unmodified version of the profiles, skip to [#Build the ISO](#Build_the_ISO). Otherwise, if you wish to adapt or customize one of archiso's shipped profiles, copy it from `/usr/share/archiso/configs/profile-name/` to a writable directory with a name of your choice. For example:

```
$ cp -r /usr/share/archiso/configs/releng archlive
```

Proceed to the following sections to customize and build the custom profile.

### Profile structure

An archiso profile contains configuration that defines the resulting ISO image. The profile structure is documented in `/usr/share/doc/archiso/README.profile.rst`[[1]](https://gitlab.archlinux.org/archlinux/archiso/-/blob/master/docs/README.profile.rst).

### Selecting packages

Edit `packages.x86_64` to select which packages are to be installed on the live system image, listing packages line by line.

#### Custom local repository

To add packages not located in standard Arch repositories (e.g. packages from the [AUR](/title/AUR "AUR") or customized with the [ABS](/title/ABS "ABS")), set up a [custom local repository](/title/Custom_local_repository "Custom local repository") and add your custom packages to it. Then add your repository to `pacman.conf` as follows:

```
archlive/pacman.conf
```

```
...
[customrepo]
SigLevel = Optional TrustAll
Server = file:///path/to/customrepo
...
```

**Note**

* The ordering within `pacman.conf` matters. To give top priority to your custom repository, place it above the other repository entries.
* This `pacman.conf` is only used for building the image. It will not be used in the live environment. To do this, see [#Adding repositories to the image](#Adding_repositories_to_the_image).
* Ensure that the repository is located in a directory accessible by the *mkarchiso* process, such as `/tmp`, to ensure the repository is read correctly during the image building process.

#### Packages from multilib

To install packages from the [multilib](/title/Multilib "Multilib") repository, simply uncomment that repository in `pacman.conf`.

### Adding files to image

The `airootfs` directory is used as the starting point for the [root directory](https://en.wikipedia.org/wiki/Root_directory "wikipedia:Root directory") (`/`) of the live system on the image. All its contents will be copied over to the working directory before packages are installed.

Place any custom files and/or directories in the desired location under `airootfs/`. For example, if you have custom nftables rules on your current system you want to be used on your live image, copy them over as such:

```
$ cp /etc/nftables.conf archlive/airootfs/etc/
```

Similarly, some care is required for special configuration files that reside somewhere down the hierarchy. Missing parts of the directory structure can be simply created with [mkdir(1)](https://man.archlinux.org/man/mkdir.1).

**Tip** To add a file to the install user's home directory, place it in `archlive/airootfs/root/`. To add a file to all other users home directories, place it in `archlive/airootfs/etc/skel/`.

**Note** Custom files that conflict with those provided by packages will be overwritten unless a package specifies them as [backup files](/title/Pacman/Pacnew_and_Pacsave#Package_backup_files "Pacman/Pacnew and Pacsave").

By default, [permissions](/title/Permissions "Permissions") will be `644` for files and `755` for directories. All of them will be owned by the root user. To set different permissions or ownership for specific files and/or folders, use the `file_permissions` associative array in `profiledef.sh`. See [README.profile.rst](https://gitlab.archlinux.org/archlinux/archiso/-/blob/master/docs/README.profile.rst) for details.

### Adding repositories to the image

To add a repository that can be used in the live environment, create a [suitably modified](/title/Pacman#Repositories_and_mirrors "Pacman") `pacman.conf` and place it in `archlive/airootfs/etc/`.

If the repository also uses a key, place the key in `archlive/airootfs/usr/share/pacman/keyrings/`. The key file name must end with `.gpg`. Additionally, the key must be trusted. This can be accomplished by creating a GnuPG exported trust file in the same directory. The file name must end with `-trusted`. The first field is the key fingerprint, and the second is the trust. You can reference `/usr/share/pacman/keyrings/archlinux-trusted` for an example.

#### ArchZFS example

![](/images/7/77/Merge-arrows-2.svg)**This article or section is a candidate for merging with [Install Arch Linux on ZFS#Create a custom ISO](/title/Install_Arch_Linux_on_ZFS#Create_a_custom_ISO "Install Arch Linux on ZFS").**

**Notes:** Keep ArchZFS ISO instructions in a single place. (Discuss in [Talk:Archiso](https://wiki.archlinux.org/title/Talk%3AArchiso))

The files in this example are:

```
airootfs
├── etc
│   ├── pacman.conf
│   └── pacman.d
│       └── archzfs_mirrorlist
└── usr
    └── share
        └── pacman
            └── keyrings
                ├── archzfs.gpg
                └── archzfs-trusted
```

```
airootfs/etc/pacman.conf
```

```
...
[archzfs]
Include = /etc/pacman.d/archzfs_mirrorlist
...
```

```
airootfs/etc/pacman.d/archzfs_mirrorlist
```

```
Server = https://github.com/archzfs/archzfs/releases/download/experimental
```

```
airootfs/usr/share/pacman/keyrings/archzfs-trusted
```

```
3A9917BF0DED5C13F69AC68FABEC0A1208037BE9:4:
```

Import and trust the key (during image build or post-boot setup script):

```
$ curl -Lo archzfs.gpg 'https://github.com/archzfs/archzfs-keyring/raw/master/keyring/packager/archzfs/3A9917BF0DED5C13F69AC68FABEC0A1208037BE9/3A9917BF0DED5C13F69AC68FABEC0A1208037BE9.asc'
# pacman-key --add archzfs.gpg
# pacman-key --lsign-key 3A9917BF0DED5C13F69AC68FABEC0A1208037BE9
```

### Kernel

Although both archiso's included profiles only have [linux](https://archlinux.org/packages/?name=linux), ISOs can be made to include other or even multiple [kernels](/title/Kernels "Kernels").

First, edit `packages.x86_64` to include kernel package names that you want. When *mkarchiso* runs, it will include all `work_dir/airootfs/boot/vmlinuz-*` and `work_dir/boot/initramfs-*.img` files in the ISO (and additionally in the FAT image used for UEFI booting).

archiso's included profiles provide a [mkinitcpio](/title/Mkinitcpio "Mkinitcpio") configuration file in `airootfs/etc/mkinitcpio.conf.d/archiso.conf` which can be adjusted if needed.

Finally create [boot loader configuration](#Boot_loader) to allow booting the kernel(s).

### Boot loader

Archiso supports [syslinux](/title/Syslinux "Syslinux") for BIOS booting and [GRUB](/title/GRUB "GRUB") or [systemd-boot](/title/Systemd-boot "Systemd-boot") for UEFI booting. Refer to the articles of the [boot loaders](/title/Boot_loader "Boot loader") for information on their configuration syntax.

**Tip**

* The **releng** profile by default builds into an ISO that supports both BIOS and UEFI booting when burned to an optical disc using El Torito, or when written to a hard disk (or USB flash drive, or similar) using [Isohybrid](https://wiki.syslinux.org/wiki/index.php?title=Isohybrid).
* Due to the modular nature of isolinux, you are able to use lots of addons since all *.c32* files are copied and available to you. Take a look at the [official syslinux site](https://wiki.syslinux.org/wiki/index.php/SYSLINUX) and the [archiso git repo](https://gitlab.archlinux.org/archlinux/archiso/-/tree/master/configs/releng/syslinux). Using said addons, it is possible to make visually attractive and complex menus. See [[2]](https://wiki.syslinux.org/wiki/index.php?title=Comboot/menu.c32).

mkarchiso expects that GRUB configuration is in the `grub` directory, [systemd-boot](/title/Systemd-boot "Systemd-boot") configuration is in the `efiboot/loader` directory and [syslinux](/title/Syslinux "Syslinux") configuration in the `syslinux` directory.

#### UEFI Secure Boot

If you want to make your archiso bootable on a UEFI Secure Boot enabled environment, you must use a signed [boot loader](/title/Boot_loader "Boot loader"). You can follow the instructions on [Secure Boot#Booting an installation medium](/title/Secure_Boot#Booting_an_installation_medium "Secure Boot").

#### Adjust the size of the CoW filesystem

By default, archiso limits the in-memory copy-on-write (CoW) filesystem to 256 MiB. See [BBS#210389](https://bbs.archlinux.org/viewtopic.php?pid=1628972#p1628972) and [FS#45618](https://bugs.archlinux.org/task/45618). This limits the amount of data that can be written to the live environment after booting. For example, installing large software packages may fail because the CoW filesystem runs out of space.

To change the size of the CoW filesystem, use the `cow_spacesize=` [kernel parameter](/title/Kernel_parameters "Kernel parameters") (see [mkinitcpio-archiso boot parameters](https://gitlab.archlinux.org/archlinux/mkinitcpio/mkinitcpio-archiso/blob/master/docs/README.bootparams) for details). The value can be specified as an integer with an optional unit; for example, `cow_spacesize=4G` sets the limit to 4 GiB. See [tmpfs(5) § size](https://man.archlinux.org/man/tmpfs.5#size) for details.

If you usually boot your custom profile on systems with plenty of RAM, you can change the default size of the CoW filesystem in the profile. Add `cow_spacesize=4G` to the kernel parameters in the systemd-boot, GRUB, and Syslinux configuration files:

* systemd-boot: `archlive/efiboot/loader/entries/01-archiso-linux.conf` and `archlive/efiboot/loader/entries/02-archiso-speech-linux.conf`
* GRUB: `archlive/grub/grub.cfg` and `archlive/grub/loopback.cfg`
* Syslinux: `archlive/syslinux/archiso_sys-linux.cfg`

The CoW filesystem can also be resized after booting:

```
mount -o remount,size=4G /run/archiso/cowspace
```

### systemd units

To [enable](/title/Enable "Enable") systemd services/sockets/timers for the live environment, you need to manually create the symbolic links just as `systemctl enable` does it.

For example, to enable `gpm.service`, which contains `WantedBy=multi-user.target`, run:

```
$ mkdir -p archlive/airootfs/etc/systemd/system/multi-user.target.wants
$ ln -s /usr/lib/systemd/system/gpm.service archlive/airootfs/etc/systemd/system/multi-user.target.wants/
```

The required symlinks can be found out by reading the systemd unit, or if you have the service installed, by [enabling](/title/Enabling "Enabling") it and observing the systemctl output.

#### Login manager

Starting X at boot is done by enabling your login manager's [systemd](/title/Systemd "Systemd") service. If you do not know which *.service* to enable, you can easily find out in case you are using the same program on the system you build your ISO on. Just use:

```
$ ls -l /etc/systemd/system/display-manager.service
```

Now create the same symlink in `archlive/airootfs/etc/systemd/system/`. For LXDM:

```
$ ln -s /usr/lib/systemd/system/lxdm.service archlive/airootfs/etc/systemd/system/display-manager.service
```

This will enable LXDM at system start on your live system.

#### Changing automatic login

The configuration for getty's automatic login is located under `airootfs/etc/systemd/system/getty@tty1.service.d/autologin.conf`.

You can modify this file to change the auto login user:

```
[Service]
ExecStart=
ExecStart=-/usr/bin/agetty --noreset --noclear --autologin username - ${TERM}
```

Or remove `autologin.conf` altogether to disable auto login.

If you are using the serial console, create `airootfs/etc/systemd/system/serial-getty@ttyS0.service.d/autologin.conf` with the following content instead:

```
[Service]
ExecStart=
ExecStart=-/usr/bin/agetty --noreset --noclear --autologin root --keep-baud 115200,57600,38400,9600 - ${TERM}
```

### Users and passwords

To create [users](/title/User "User") in the live environment, run [useradd(8)](https://man.archlinux.org/man/useradd.8) within the live system. This can be achieved with a [Pacman hook](/title/Pacman_hook "Pacman hook") that is later automatically removed from the image by another hook.

For example, to add the user `archie` with UID 1000, no password and supplementary groups `adm`, `wheel` and `uucp`, create a hook with the following contents (check [Pacman#Hooks](/title/Pacman#Hooks "Pacman") and [alpm-hooks(5)](https://man.archlinux.org/man/alpm-hooks.5) for details):

```
archlive/airootfs/etc/pacman.d/hooks/20-archie-user.hook
```

```
# remove from airootfs!
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = base

[Action]
Description = Creating user 'archie' with UID 1000...
When = PostTransaction
Depends = shadow
Exec = /usr/bin/useradd -u 1000 -G adm,wheel,uucp -p '' -s /usr/bin/zsh -m archie
```

If you want to define a password for the user, generate a password hash with `openssl passwd -6` and pass it with the `-p` option to [useradd(8)](https://man.archlinux.org/man/useradd.8) instead.

### Keymaps

To change the live system's default keymap on the console, add a `vconsole.conf` with the desired keymap. Check [Linux console/Keyboard configuration](/title/Linux_console/Keyboard_configuration "Linux console/Keyboard configuration") and [vconsole.conf(5)](https://man.archlinux.org/man/vconsole.conf.5) for details and more options.

For example, to change the console's and X11's default keymap to German (`de-latin1`), create `archlive/airootfs/etc/vconsole.conf` with the following contents:

```
archlive/airootfs/etc/vconsole.conf
```

```
KEYMAP=de-latin1
XKBLAYOUT=de
```

### Locales

To change the live system's [locale](/title/Locale "Locale"), you must first enable and generate the localization files. For this to work you must add a custom `locale.gen` with the required locales and run `locale-gen` within the live system. This then enables you to also change the system's default locale.

For example, to enable `de_DE.UTF-8 UTF-8` and `en_US.UTF-8 UTF-8`, create `archlive/airootfs/etc/locale.gen` with the following contents (check [Locale#Generating locales](/title/Locale#Generating_locales "Locale") for details):

```
archlive/airootfs/etc/locale.gen
```

```
de_DE.UTF-8 UTF-8
en_US.UTF-8 UTF-8
```

Pacman will automatically run `locale-gen` during the installation of the [glibc](https://archlinux.org/packages/?name=glibc) package.

Optionally, you can then change the live system's default locale by adding a custom `locale.conf`. For example, to change the default locale to `de_DE.UTF-8`, create `archlive/airootfs/etc/locale.conf` with the following contents (check [Locale#Variables](/title/Locale#Variables "Locale") and [locale.conf(5)](https://man.archlinux.org/man/locale.conf.5) for details):

```
archlive/airootfs/etc/locale.conf
```

```
LANG=de_DE.UTF-8
```

### Changing the distribution name used in the ISO

Start by copying the file `/etc/os-release` into the `etc/` folder in the rootfs. Then, edit the file accordingly. You can also change the name inside of GRUB and syslinux.

## Build the ISO

Build an ISO which you can then burn to CD or USB by running:

```
$ mkarchiso -v -r -w /tmp/archiso-tmp -o /path/to/out_dir /path/to/profile
```

* `-w` specifies the working directory. If the option is not specified, it will default to `work` in the current directory. If memory allows, it is preferred to place the working directory on [tmpfs](/title/Tmpfs "Tmpfs") (as shown above) to speed up the process.
* `-r` deletes the working directory (if it was created by *mkarchiso*) after successfully building the ISO.
* `-o` specifies the directory where the built ISO image will be placed. If the option is not specified, it will default to `out` in the current directory.
* It should be noted the profile file `profiledef.sh` cannot be specified when running mkarchiso, only the path to the directory containing it.

Replace `/path/to/profile` with the path to your custom profile, or with `/usr/share/archiso/configs/releng` if you are building an unmodified profile.

**Note** When mkarchiso is run as a regular (non-root) user, pacman will not be able to download the packages to `/var/cache/pacman/pkg/` on the host and will instead use `/tmp/`. This can be solved by giving your user write permissions to the `/var/cache/pacman/pkg` directory using [Access Control Lists](/title/Access_Control_Lists "Access Control Lists"):

```
# setfacl -m 'u:username:rwX' /var/cache/pacman/pkg
```

When run, the script will download the packages you specified and install them to `work_directory/x86_64/airootfs/`, apply your customizations and finally write the built ISO into the output directory.

### Removal of work directory

**Warning** If *mkarchiso* is interrupted, run [findmnt(8)](https://man.archlinux.org/man/findmnt.8) to make sure there are no mount binds before deleting it - otherwise, **you may lose data** (e.g. an external device mounted at `/run/media/user/label` gets bound within `work/x86_64/airootfs/run/media/user/label` during the build process).

Temporary files are copied into a work directory. If *mkarchiso* is run with the `-r` option, it will delete the work directory after successfully building the ISO as long as the directory did not exist beforehand. Alternatively, you can delete the work directory manually:

```
$ unshare --map-auto --map-root-user -- rm -rf /path/to/work_dir
```

## Using the ISO

See [Installation guide#Prepare an installation medium](/title/Installation_guide#Prepare_an_installation_medium "Installation guide") for various options.

## Test the ISO in QEMU

[Install](/title/Install "Install") the optional dependencies [qemu-desktop](https://archlinux.org/packages/?name=qemu-desktop) and [edk2-ovmf](https://archlinux.org/packages/?name=edk2-ovmf).

Use the convenience script `run_archiso` to boot a built ISO using [QEMU](/title/QEMU "QEMU").

```
$ run_archiso -i /path/to/archlinux-yyyy.mm.dd-x86_64.iso
```

**Tip** As well as the VNC/SDL screen, the script forwards TCP connections from host port 60022 to guest port 22, which the guest's SSH daemon listens on. This can be used in complement with [#Prepare an ISO for an installation via SSH](#Prepare_an_ISO_for_an_installation_via_SSH).

## Tips and tricks

### Run setup commands as part of the ISO build process

When creating a custom profile, some modifications will require you to run setup commands within the live system's environment before creating the ISO. For example, if you want to add custom users, the simplest way is to run `useradd` within the live system to generate the necessary localization files.

To run setup commands before creating the ISO, add a [Pacman hook](/title/Pacman_hook "Pacman hook") below `archlive/airootfs/etc/pacman.d/hooks/`. Check [Pacman#Hooks](/title/Pacman#Hooks "Pacman") and [alpm-hooks(5)](https://man.archlinux.org/man/alpm-hooks.5) for details on how to create custom Pacman hooks. Also check [#Users and passwords](#Users_and_passwords) for an example.

Since these setup hooks are often required to run just once as part of the ISO build process, the **releng** profile includes a Pacman hook that removes any Pacman hook that is marked with the string `"remove from airootfs"`. So, if you don't want your Pacman hook to also apply on the running live system, add the following comment to your Pacman hook:

```
# remove from airootfs!
```

### Prepare an ISO for an installation via SSH

**Note** Since `archlinux-2021.02.01-x86_64.iso`, [cloud-init support](https://gitlab.archlinux.org/archlinux/archiso/-/tree/bd2b861aa39167e4fc658a354071b95fbd050c0f/configs/releng/airootfs/etc/systemd/system/cloud-init.target.wants) is provided, and `sshd.service` is [enabled by default](https://gitlab.archlinux.org/archlinux/archiso/-/blob/bd2b861aa39167e4fc658a354071b95fbd050c0f/configs/releng/airootfs/etc/systemd/system/multi-user.target.wants/sshd.service).

To [install Arch Linux via SSH](/title/Install_Arch_Linux_via_SSH "Install Arch Linux via SSH") without any interaction with the system, an SSH public key must be placed in `authorized_keys`.

Adding the SSH key can either be done manually (explained here), or [by cloud-init](/title/Install_Arch_Linux_via_SSH#Installation_on_a_headless_server "Install Arch Linux via SSH").

To add the key manually, first [copy archiso's releng profile](#Prepare_a_custom_profile) to a writable directory. Then create a `.ssh` directory in the home directory of the user which will be used to log in. The following example will be using the root user.

```
$ mkdir archlive/airootfs/root/.ssh
```

Add the SSH public key(s), which will be used to log in, to `authorized_keys`:

```
$ cat ~/.ssh/key1.pub ~/.ssh/key2.pub >> archlive/airootfs/root/.ssh/authorized_keys
```

Set correct [permissions](/title/Permissions "Permissions") and ownership for the `.ssh` directory and the `authorized_keys` file:

```
archlive/profiledef.sh
```

```
...
file_permissions=(
  ...
  ["/root"]="0:0:0750"
  ["/root/.ssh"]="0:0:0700"
  ["/root/.ssh/authorized_keys"]="0:0:0600"
)
```

Finally [build the ISO](#Build_the_ISO). Upon booting the ISO, [OpenSSH](/title/OpenSSH "OpenSSH") will start and it will be possible to log in using the corresponding SSH private key(s).

### Automatically connect to a Wi-Fi network using iwd

Create `/var/lib/iwd/` inside the profile's `airootfs` directory and set the correct permissions:

```
$ mkdir -p archlive/airootfs/var/lib/iwd
```

```
archlive/profiledef.sh
```

```
...
file_permissions=(
  ...
  ["/var/lib/iwd"]="0:0:0700"
)
```

Follow the instructions in [iwd#Network configuration](/title/Iwd#Network_configuration "Iwd") and [iwd.network(5)](https://man.archlinux.org/man/iwd.network.5) to create a network configuration file for your Wi-Fi network.

Save the configuration file inside `archlive/airootfs/var/lib/iwd/`.

## Troubleshooting

### Window manager freezes

If you want to use a [window manager](/title/Window_manager "Window manager") in the Live CD, you must add the necessary and correct [video drivers](/title/Video_driver "Video driver"), or the WM may freeze on loading.

## See also

* [Archiso project page](https://gitlab.archlinux.org/archlinux/archiso)
* [Official documentation](https://gitlab.archlinux.org/archlinux/archiso/-/tree/master/docs)
* [Arch Linux Release Engineering mailing list](https://lists.archlinux.org/mailman3/lists/arch-releng.lists.archlinux.org/)
* #archlinux-releng — Arch Linux Release Engineering IRC channel
* [archiso-manager — the tool used for building the official monthly ISOs](https://github.com/pierres/archiso-manager)

Retrieved from "<https://wiki.archlinux.org/index.php?title=Archiso&oldid=886517>"

[Categories](/title/Special%3ACategories "Special:Categories"):

* [Live Arch systems](/title/Category%3ALive_Arch_systems "Category:Live Arch systems")
* [Installation process](/title/Category%3AInstallation_process "Category:Installation process")
* [Arch projects](/title/Category%3AArch_projects "Category:Arch projects")

Hidden category:

* [Pages or sections flagged with Template:Merge](/title/Category%3APages_or_sections_flagged_with_Template%3AMerge "Category:Pages or sections flagged with Template:Merge")

* This page was last edited on 1 October 2026, at 06:39.
* Content is available under [GNU Free Documentation License 1.3 or later](https://www.gnu.org/copyleft/fdl.html) unless otherwise noted.

* [Privacy policy](https://terms.archlinux.org/docs/privacy-policy/)
* [About ArchWiki](/title/ArchWiki%3AAbout)
* [Disclaimers](/title/ArchWiki%3AGeneral_disclaimer)
* [Code of conduct](https://terms.archlinux.org/docs/code-of-conduct/ "archlinux-service-agreements:code-of-conduct")
* [Terms of service](https://terms.archlinux.org/docs/terms-of-service/ "archlinux-service-agreements:terms-of-service")

* [![GNU Free Documentation License 1.3 or later](/resources/assets/licenses/gnu-fdl.png)](https://www.gnu.org/copyleft/fdl.html)
* ![](/resources/assets/mediawiki_compact.svg)

Search

Search

[ ]

Toggle the table of contents

archiso

Add topic