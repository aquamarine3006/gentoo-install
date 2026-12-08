# gentoo-install

A collection of scripts and configuration files designed to automate the Gentoo Linux installation process.

## Status

In progress.

## Layout

* `gentooinstall.sh`, `start-gentoo-install`: Installation scripts
* `make.conf`, `fstab`, `.config`: System configuration files
* `wifion.sh`: Network setup script
* `xrdb/`, `.xinitrc`: X11/desktop environment configuration
* `wallpaper.png`: Custom asset

## Usage

Run the installation script to begin the process:

    ./start-gentoo-install

Ensure you review the configuration files (`make.conf`, `fstab`) to match your hardware requirements before execution.
