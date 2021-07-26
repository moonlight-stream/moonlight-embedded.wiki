## Raspbian/OSMC

Packages are available for the Debian based distro Raspbian.

**NOTE: The Raspbian package repository has changed. To receive further updates, you must follow the commands below to add the new Cloudsmith repository then update the package.**

[![Hosted By: Cloudsmith](https://img.shields.io/badge/OSS%20hosting%20by-cloudsmith-blue?logo=cloudsmith&style=for-the-badge)](https://cloudsmith.com)

Run this command to install the APT repository:
```
curl -1sLf 'https://dl.cloudsmith.io/public/moonlight-game-streaming/moonlight-embedded/setup.deb.sh' | sudo -E bash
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