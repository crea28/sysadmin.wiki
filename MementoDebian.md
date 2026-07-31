# Memento GNU-Debian

# GNU/Debian Commands Cheat Sheet

| Command | Description |
|---------|-------------|
| sudo apt update | Update the list of available packages and versions |
| sudo apt upgrade | Install available package updates |
| sudo apt dist-upgrade | Perform an upgrade, handling dependencies intelligently |
| sudo apt install <package_name> | Install a specific package |
| sudo apt remove <package_name> | Remove a specific package (without configuration files) |
| sudo apt purge <package_name> | Remove a package and its configuration files |
| sudo apt autoremove | Remove unused packages and dependencies |
| sudo apt search <package_name> | Search for a package in the repositories |
| sudo apt-cache show <package_name> | Show detailed information about a package |
| sudo dpkg -i <package.deb> | Install a local .deb package |
| sudo dpkg -r <package_name> | Remove an installed .deb package |
| sudo dpkg --configure -a | Reconfigure packages that were not fully installed |
| sudo dpkg -l | List all installed packages |
| sudo dpkg -L <package_name> | List the files installed by a package |
| sudo dpkg -S <filename> | Find which package installed a particular file |
| sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys <key> | Add a GPG key for package verification |
| sudo add-apt-repository ppa:<repository_name> | Add a Personal Package Archive (PPA) |
| sudo apt update && sudo apt upgrade -y | Update and upgrade system packages automatically |
| sudo apt full-upgrade | Upgrade all packages, including kernel and distribution changes |
| sudo apt-mark hold <package_name> | Prevent a package from being upgraded |
| sudo apt-mark unhold <package_name> | Allow a package to be upgraded again |
| apt list --installed | List all installed packages |
| apt list --upgradable | List all upgradable packages |
| sudo apt-get clean | Remove downloaded package files to free up space |
| sudo apt-get autoclean | Remove obsolete package files |
| sudo dpkg-reconfigure <package_name> | Reconfigure an installed package (useful for re-triggering configuration prompts) |
| sudo apt policy <package_name> | Show installed and candidate versions of a package |
| sudo apt show <package_name> | Display details about a package |
| lsb_release -a | Display detailed information about the Debian version |
| sudo dpkg-reconfigure tzdata | Reconfigure the system time zone |
| lsblk | List block devices like drives and partitions |
| dpkg --get-selections | List all installed packages with selection status |
| dpkg --set-selections | Set package selections (used with package management tools) |


### Debian Upgrade
#### From 11 to 12
- Backup system and datas
- Edit sources.list
> :%s/bullseye/bookworm/g
- Update and upgrade
> apt update

> apt upgrade --without-new-pkgs

> apt full-upgrade

> apt --purge autoremove
- Reboot
> reboot
- Last check
> lsb_release -a

> cat /etc/debian_version


### Debian Packages
- Find and delete/purge broken packages
> dpkg -l | grep "^iU"

> apt-get remove --purge $(dpkg -l | grep "^iU" | awk '{print $2}')

- Find and delete/purge old packages
> dpkg -l | grep "^rc"

> apt-get remove --purge $(dpkg -l | awk '/^rc/{print $2}')

### Journal Log
- Purge log journal 
> journalctl --disk-usage

> journalctl --rotate # Force rotation

> journalctl --vacuum-size=8M