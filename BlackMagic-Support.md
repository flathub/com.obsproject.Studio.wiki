Extra libraries are required for BlackMagic device support but sadly they are proprietary and their website does not provide easy access to download it so you must build it manually.

1. Install `flatpak-builder`
2. Clone the repo `git clone https://github.com/flathub/com.obsproject.Studio.git` and `cd` into it.
3. Download the linked [Desktop Video](https://www.blackmagicdesign.com/support/download/ceb304a75100442e9e763d6b371690d0/Linux) software for Linux  into the created directory.
4. Run `flatpak-builder builddir --force-clean com.obsproject.Studio.BlackMagicLibs.json --user --install`

Upon next open of OBS Studio it should work. All downloaded files can also be safely deleted. Only 64bit is supported currently but it is possible to add 32bit support if needed.
