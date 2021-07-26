## Raspbian/OSMC

Packages are available for the Debian based distro Raspbian.

[![Hosted By: Cloudsmith](https://img.shields.io/badge/OSS%20hosting%20by-cloudsmith-blue?logo=cloudsmith&style=for-the-badge)](https://cloudsmith.com)

**NOTE: The Raspbian package repository has changed since v2.4.11 was released last year. To update to v2.5.0 and later, you must run the command below to add the new repository.**

Run this command to add the Raspbian repository:
```
curl -1sLf 'https://dl.cloudsmith.io/public/moonlight-game-streaming/moonlight-embedded/setup.deb.sh' | distro=raspbian codename=buster sudo -E bash
```

Install the package using

```
sudo apt install moonlight-embedded
```

Update the package using

```
sudo apt update
sudo apt upgrade
```

## ArchLinux

Source package for ArchLinux is available in [AUR](https://aur.archlinux.org/packages/moonlight-embedded/)

Prebuilt binary packages for ArchLinux ARM (armv6h/armv7h) are available, add those lines to you */etc/pacman.conf*
```
[moonlight]
Server = http://archive.itimmer.nl/archlinux/$repo/os/$arch
```

Fetch and install the GPG key

```
wget http://archive.itimmer.nl/itimmer.gpg
sudo pacman-key --add itimmer.gpg
```

Install package using the following command
```
pacman -Sy moonlight-embedded
```