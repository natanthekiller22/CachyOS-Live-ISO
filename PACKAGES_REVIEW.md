# CachyOS Live ISO - Package List for Review

**Instructions:**
- ✅ = Keep this package
- ❌ = Remove this line or comment it out with #
- Packages marked with **(AUR)** may fail if AUR is down - consider removing them
- Packages marked with **(CURRENT)** are already in your ISO

---

## BASE SYSTEM & CORE

```
✅ base                           # (CURRENT) Base system
✅ linux-cachyos                  # (CURRENT) CachyOS optimized kernel
✅ linux-cachyos-headers          # Kernel headers for DKMS
✅ linux-cachyos-nvidia           # (CURRENT) NVIDIA driver support
✅ linux-cachyos-nvidia-open      # Open source NVIDIA driver
✅ linux-firmware                 # (CURRENT) Device firmware
✅ linux-firmware-marvell         # (CURRENT) Marvell firmware
✅ intel-ucode                    # (CURRENT) Intel microcode updates
✅ amd-ucode                      # (CURRENT) AMD microcode updates
✅ mkinitcpio                     # (CURRENT) Initramfs generator
✅ mkinitcpio-archiso             # (CURRENT) Archiso hooks
✅ archlinux-keyring              # (CURRENT) Arch Linux package signing keys
✅ cachyos-keyring                # (CURRENT) CachyOS package signing keys
✅ cachyos-mirrorlist             # (CURRENT) CachyOS mirror list
✅ cachyos-v3-mirrorlist          # (CURRENT) CachyOS v3 mirrors
✅ cachyos-v4-mirrorlist          # (CURRENT) CachyOS v4 mirrors
```

---

## CACHYOS SPECIFIC TOOLS

```
✅ cachyos-hello                  # (CURRENT) CachyOS welcome app
✅ cachyos-hooks                  # (CURRENT) CachyOS system hooks
✅ cachyos-settings               # (CURRENT) CachyOS settings
✅ cachyos-rate-mirrors           # (CURRENT) Mirror ranking tool
✅ cachyos-cli-installer-new      # (CURRENT) CLI installer
✅ cachyos-calamares-qt6-next-grub # (CURRENT) GUI installer
✅ cachy-chroot                   # (CURRENT) Chroot helper
✅ cachy-browser                  # (CURRENT) CachyOS browser (Firefox fork)
✅ cachy-update                   # System update helper
✅ chwd                           # (CURRENT) Hardware detection tool
```

---

## DESKTOP ENVIRONMENT - i3wm

### Core i3wm (REPLACES KDE PLASMA)
```
✅ i3-wm                          # i3 window manager (BASE ONLY - NO CONFIG)
✅ i3status                       # Default status bar for i3
✅ i3lock                         # i3 screen locker
✅ dmenu                          # Application launcher
✅ xorg-server                    # (CURRENT) X server
✅ xorg-xinit                     # (CURRENT) X initialization
✅ xorg-xrandr                    # (CURRENT) Display configuration
✅ xorg-xkill                     # (CURRENT) Kill X applications
✅ xorg-xrdb                      # (CURRENT) X resource database
```

### Enhanced i3 Tools (OPTIONAL - You can remove these)
```
❌ i3status-rust                  # Modern status bar (alternative to i3status)
❌ polybar                        # Popular status bar
❌ rofi                           # Application launcher (alternative to dmenu)
❌ autotiling                     # Automatic tiling for i3
❌ picom-ibhagwan-git             # (AUR) Compositor for transparency/effects
❌ bspwm                          # Alternative tiling WM
❌ sxhkd                          # Hotkey daemon
```

---

## TERMINAL & SHELL

### Terminal Emulators
```
✅ alacritty                      # (CURRENT) GPU-accelerated terminal
❌ konsole                        # (CURRENT) KDE terminal - REMOVE if no KDE
❌ lxterminal                     # Lightweight terminal
❌ xterm                          # Classic X terminal
❌ ghostty                        # Modern terminal emulator
❌ ghostty-terminfo               # Ghostty terminfo
```

### Shell - Fish (Pick ONE shell config)
```
✅ fish                           # Fish shell
✅ cachyos-fish-config            # (CURRENT) CachyOS fish configuration
❌ fish-autopair                  # Auto-pair brackets in fish
❌ fisher                         # Fish plugin manager
❌ fish-pure-prompt               # Pure prompt for fish
```

### Shell - ZSH (Alternative to Fish)
```
❌ zsh                            # Z shell
❌ cachyos-zsh-config             # CachyOS zsh configuration
❌ oh-my-zsh-git                  # (AUR) Oh My Zsh framework
❌ zsh-autosuggestions            # Command suggestions
❌ zsh-completions                # Additional completions
❌ zsh-history-substring-search   # History search
❌ zsh-syntax-highlighting        # Syntax highlighting
❌ zsh-theme-powerlevel10k        # Powerlevel10k theme
❌ powerline-fonts                # Fonts for powerline
```

### Shell Utilities
```
✅ bash-completion                # (CURRENT) Bash completions
✅ starship                       # Modern cross-shell prompt
✅ tmux                           # Terminal multiplexer
✅ fzf                            # Fuzzy finder
✅ zoxide                         # Smarter cd command
```

---

## FONTS

### Essential Fonts
```
✅ noto-fonts                     # (CURRENT) Google Noto fonts
✅ noto-fonts-cjk                 # (CURRENT) CJK (Chinese/Japanese/Korean)
✅ ttf-dejavu                     # (CURRENT) DejaVu fonts
✅ ttf-liberation                 # (CURRENT) Liberation fonts
✅ ttf-opensans                   # (CURRENT) Open Sans
✅ ttf-bitstream-vera             # (CURRENT) Bitstream Vera
✅ opendesktop-fonts              # (CURRENT) Open desktop fonts
```

### Nerd Fonts (Icon fonts for terminals/i3 - LOTS OF THEM, pick what you need)
```
❌ ttf-nerd-fonts-symbols         # Core nerd font symbols
❌ ttf-nerd-fonts-symbols-common  # Common symbols
❌ ttf-nerd-fonts-symbols-mono    # Mono symbols
❌ ttf-jetbrains-mono-nerd        # JetBrains Mono (RECOMMENDED for coding)
❌ ttf-firacode-nerd              # Fira Code (RECOMMENDED for coding)
❌ ttf-hack-nerd                  # Hack font
❌ ttf-cascadia-code-nerd         # Cascadia Code
❌ ttf-meslo-nerd                 # Meslo
❌ ttf-iosevka-nerd               # Iosevka
❌ ttf-fantasque-nerd             # Fantasque Sans
❌ ttf-intel-one-mono             # Intel One Mono
❌ ttf-0xproto-nerd
❌ ttf-3270-nerd
❌ ttf-agave-nerd
❌ ttf-anonymouspro-nerd
❌ ttf-arimo-nerd
❌ ttf-bigblueterminal-nerd
❌ ttf-bitstream-vera-mono-nerd
❌ ttf-cascadia-mono-nerd
❌ ttf-cousine-nerd
❌ ttf-d2coding-nerd
❌ ttf-daddytime-mono-nerd
❌ ttf-dejavu-nerd
❌ ttf-envycoder-nerd
❌ ttf-gohu-nerd
❌ ttf-go-nerd
❌ ttf-heavydata-nerd
❌ ttf-iawriter-nerd
❌ ttf-ibmplex-mono-nerd
❌ ttf-inconsolata-go-nerd
❌ ttf-inconsolata-lgc-nerd
❌ ttf-inconsolata-nerd
❌ ttf-intone-nerd
❌ ttf-iosevkaterm-nerd
❌ ttf-iosevkatermslab-nerd
❌ ttf-lekton-nerd
❌ ttf-liberation-mono-nerd
❌ ttf-lilex-nerd
❌ ttf-martian-mono-nerd
❌ ttf-monofur-nerd
❌ ttf-monoid-nerd
❌ ttf-mononoki-nerd
❌ ttf-mplus-nerd
❌ ttf-noto-nerd
❌ ttf-profont-nerd
❌ ttf-proggyclean-nerd
❌ ttf-recursive-nerd
❌ ttf-roboto-mono-nerd
❌ ttf-sharetech-mono-nerd
❌ ttf-sourcecodepro-nerd
❌ ttf-space-mono-nerd
❌ ttf-terminus-nerd
❌ ttf-tinos-nerd
❌ ttf-ubuntu-mono-nerd
❌ ttf-ubuntu-nerd
❌ ttf-victor-mono-nerd
❌ ttf-zed-mono-nerd
❌ otf-aurulent-nerd
❌ otf-codenewroman-nerd
❌ otf-comicshanns-nerd
❌ otf-commit-mono-nerd
❌ otf-droid-nerd
❌ otf-firamono-nerd
❌ otf-geist-mono-nerd
❌ otf-hasklig-nerd
❌ otf-hermit-nerd
❌ otf-monaspace-nerd
❌ otf-opendyslexic-nerd
❌ otf-overpass-nerd
❌ otf-font-awesome              # Font Awesome icons
❌ ttf-icomoon-feather           # Feather icons
❌ ttf-comfortaa                 # Comfortaa font
```

---

## GRAPHICS & DISPLAY DRIVERS

### Core Graphics
```
✅ mesa                           # (CURRENT) Open source graphics
✅ xf86-video-amdgpu              # (CURRENT) AMD GPU driver
✅ xf86-video-fbdev               # (CURRENT) Framebuffer driver
✅ xf86-video-qxl                 # (CURRENT) QEMU/KVM driver
✅ xf86-video-vmware              # (CURRENT) VMware driver
```

### NVIDIA Drivers (YOU HAVE NVIDIA CARD)
```
✅ nvidia-utils                   # (CURRENT) NVIDIA utilities
✅ lib32-nvidia-utils             # 32-bit NVIDIA utilities (for gaming)
✅ nvidia-settings                # NVIDIA control panel
✅ opencl-nvidia                  # NVIDIA OpenCL
✅ lib32-opencl-nvidia            # 32-bit OpenCL
```

### Input Drivers
```
✅ xf86-input-elographics         # (CURRENT) Touchscreen
✅ xf86-input-evdev               # (CURRENT) Generic input
✅ xf86-input-libinput            # (CURRENT) Modern input
✅ xf86-input-synaptics           # (CURRENT) Touchpad
✅ xf86-input-vmmouse             # (CURRENT) VM mouse
✅ xf86-input-void                # (CURRENT) Void driver
```

---

## AUDIO

```
✅ pipewire                       # (CURRENT) Audio server
✅ pipewire-alsa                  # (CURRENT) ALSA support
✅ pipewire-jack                  # (CURRENT) JACK support
✅ pipewire-pulse                 # (CURRENT) PulseAudio replacement
✅ wireplumber                    # (CURRENT) PipeWire session manager
✅ alsa-utils                     # (CURRENT) ALSA utilities
✅ rtkit                          # (CURRENT) Realtime scheduling
✅ realtime-privileges            # (CURRENT) Realtime permissions
✅ pamixer                        # CLI volume control
✅ pulsemixer                     # TUI volume control
```

### Audio Players/Tools
```
❌ mpd                            # Music Player Daemon
❌ mpc                            # MPD client
❌ ncmpcpp                        # MPD TUI client
❌ mpdris2-git                    # (AUR) MPRIS support for MPD
```

---

## NETWORKING

### Core Network
```
✅ networkmanager                 # (CURRENT) Network management
✅ network-manager-applet         # NetworkManager tray applet
✅ nm-connection-editor           # NetworkManager GUI
✅ modemmanager                   # (CURRENT) Mobile broadband
✅ mobile-broadband-provider-info # (CURRENT) Provider database
✅ wpa_supplicant                 # (CURRENT) WiFi authentication
✅ iwd                            # (CURRENT) Intel WiFi daemon
✅ wireless_tools                 # (CURRENT) Wireless tools
✅ wireless-regdb                 # (CURRENT) Wireless regulatory DB
✅ iw                             # (CURRENT) Wireless configuration
✅ dhcpcd                         # (CURRENT) DHCP client
✅ dhclient                       # (CURRENT) Alternative DHCP client
✅ avahi                          # (CURRENT) mDNS/DNS-SD
✅ nss-mdns                       # (CURRENT) mDNS NSS module
✅ openssh                        # (CURRENT) SSH client/server
✅ net-tools                      # (CURRENT) Network tools
✅ ethtool                        # (CURRENT) Ethernet settings
✅ inetutils                      # (CURRENT) Network utilities
✅ bind                           # (CURRENT) DNS tools
✅ ndisc6                         # (CURRENT) IPv6 diagnostic tools
✅ ldns                           # (CURRENT) DNS library
```

### VPN
```
✅ openvpn                        # (CURRENT) OpenVPN
✅ vpnc                           # (CURRENT) Cisco VPN
❌ mullvad-vpn                    # Mullvad VPN client
```

### Network Tools
```
✅ nmap                           # (CURRENT) Network scanner
✅ tcpdump                        # (CURRENT) Packet analyzer
✅ traceroute                     # (CURRENT) Route tracing
✅ wget                           # (CURRENT) File downloader
✅ rsync                          # (CURRENT) File sync
✅ lftp                           # (CURRENT) FTP client
✅ lynx                           # (CURRENT) Text web browser
❌ aria2                          # Download manager
❌ speedtest-cli                  # Internet speed test
```

---

## WEB BROWSERS

```
✅ cachy-browser                  # (CURRENT) CachyOS browser (Firefox fork)
❌ firefox                        # Mozilla Firefox
```

---

## FILE MANAGERS & UTILITIES

### File Managers
```
❌ dolphin                        # (CURRENT) KDE file manager - REMOVE if no KDE
✅ mc                             # (CURRENT) Midnight Commander (TUI)
✅ ranger                         # TUI file manager
✅ yazi                           # Modern TUI file manager
```

### File Tools
```
✅ tree                           # Directory tree viewer
✅ dust                           # Disk usage analyzer
✅ erdtree                        # Modern tree alternative
✅ bat                            # Cat with syntax highlighting
✅ eza                            # Modern ls replacement
✅ lsd                            # LSDeluxe (ls alternative)
✅ ripgrep                        # Fast grep alternative
✅ sd                             # Sed alternative
✅ fzf                            # Fuzzy finder
✅ fd                             # Find alternative
```

---

## TEXT EDITORS

```
✅ vim                            # (CURRENT) Vi improved
✅ micro                          # (CURRENT) Modern terminal editor
✅ nano                           # (CURRENT) Simple editor
✅ nano-syntax-highlighting       # (CURRENT) Nano syntax files
❌ kate                           # (CURRENT) KDE text editor - REMOVE if no KDE
❌ neovim                         # Modern Vim fork
❌ visual-studio-code-bin         # (AUR) VS Code
❌ obsidian                       # (AUR) Note-taking app
```

---

## DEVELOPMENT TOOLS

### Version Control
```
✅ git                            # Git version control
✅ github-cli                     # GitHub CLI tool
✅ lazygit                        # Git TUI
```

### Languages & Runtimes
```
❌ python                         # Python 3
❌ python2                        # Python 2 (legacy)
❌ nodejs                         # Node.js
❌ npm                            # Node package manager
❌ node-gyp                       # Node native addon builder
❌ go                             # Go programming language
❌ rust                           # Rust programming language
❌ lua                            # Lua
❌ lua51                          # Lua 5.1
❌ luarocks                       # Lua package manager
```

### Build Tools
```
❌ base-devel                     # Essential build tools
❌ meson                          # Build system
❌ ninja                          # Build tool
```

### LSP & IDE Tools
```
❌ python-lsp-server              # Python LSP
❌ yaml-language-server           # YAML LSP
❌ pyright                        # Python type checker
```

---

## SYSTEM UTILITIES

### Disk & Filesystem
```
✅ gparted                        # (CURRENT) Partition editor
✅ partitionmanager               # (CURRENT) KDE partition manager
✅ parted                         # (CURRENT) CLI partition tool
✅ gpart                          # (CURRENT) Partition recovery
✅ gptfdisk                       # (CURRENT) GPT fdisk
✅ dosfstools                     # (CURRENT) FAT filesystem tools
✅ ntfs-3g                        # (CURRENT) NTFS support
✅ exfatprogs                     # (CURRENT) exFAT tools
✅ e2fsprogs                      # (CURRENT) ext2/3/4 tools
✅ btrfs-progs                    # (CURRENT) Btrfs tools
✅ xfsprogs                       # (CURRENT) XFS tools
✅ f2fs-tools                     # (CURRENT) F2FS tools
✅ jfsutils                       # (CURRENT) JFS tools
✅ nilfs-utils                    # (CURRENT) NILFS tools
✅ reiserfsprogs                  # (CURRENT) ReiserFS tools
✅ bcachefs-tools                 # (CURRENT) Bcachefs tools
✅ zfs-utils                      # (CURRENT) ZFS utilities
✅ lvm2                           # (CURRENT) LVM tools
✅ mdadm                          # (CURRENT) Software RAID
✅ dmraid                         # (CURRENT) RAID support
✅ cryptsetup                     # (CURRENT) Disk encryption
```

### Disk Recovery & Backup
```
✅ testdisk                       # (CURRENT) Data recovery
✅ ddrescue                       # (CURRENT) Data recovery
✅ partclone                      # (CURRENT) Partition cloning
✅ partimage                      # (CURRENT) Partition imaging
✅ clonezilla                     # (CURRENT) Disk cloning
```

### System Info
```
✅ hwinfo                         # (CURRENT) Hardware info
✅ hwdetect                       # (CURRENT) Hardware detection
✅ inxi                           # (CURRENT) System info
✅ lsscsi                         # (CURRENT) SCSI info
✅ dmidecode                      # (CURRENT) DMI/SMBIOS info
✅ usbutils                       # (CURRENT) USB utilities
✅ pciutils                       # PCI utilities
✅ smartmontools                  # (CURRENT) SMART monitoring
✅ nvme-cli                       # (CURRENT) NVMe management
✅ sdparm                         # (CURRENT) SCSI parameters
✅ sg3_utils                      # (CURRENT) SCSI utilities
✅ lsof                           # (CURRENT) List open files
✅ neofetch                       # System info fetcher
```

### System Management
```
✅ sudo                           # (CURRENT) Privilege elevation
✅ polkit                         # (CURRENT) Authorization framework
✅ polkit-kde-agent               # (CURRENT) KDE polkit agent - REPLACE with polkit-gnome for i3
```

---

## BOOTLOADER & BOOT TOOLS

```
✅ grub                           # (CURRENT) GRUB bootloader
✅ efibootmgr                     # (CURRENT) EFI boot manager
✅ refind                         # (CURRENT) rEFInd boot manager
✅ syslinux                       # (CURRENT) Syslinux bootloader
✅ os-prober                      # (CURRENT) OS detection
✅ memtest86+                     # (CURRENT) Memory tester
✅ memtest86+-efi                 # (CURRENT) UEFI memory tester
✅ edk2-shell                     # (CURRENT) UEFI shell
```

---

## COMPRESSION & ARCHIVES

```
✅ squashfs-tools                 # (CURRENT) SquashFS tools
✅ tar                            # Tar archiver
✅ gzip                           # Gzip compression
✅ bzip2                          # Bzip2 compression
✅ xz                             # XZ compression
✅ zip                            # ZIP archiver
✅ unzip                          # ZIP extractor
✅ p7zip                          # 7-Zip
✅ 7zip                           # 7-Zip (new version)
✅ unrar                          # RAR extractor
❌ atool                          # Archive tool wrapper
```

---

## VIRTUALIZATION & CONTAINERS

```
✅ qemu-guest-agent               # (CURRENT) QEMU guest agent
✅ open-vm-tools                  # (CURRENT) VMware tools
✅ virtualbox-guest-utils         # (CURRENT) VirtualBox guest
✅ hyperv                         # (CURRENT) Hyper-V support
✅ spice-vdagent                  # (CURRENT) SPICE agent
```

---

## GAMING (NVIDIA USER!)

### Core Gaming (CachyOS Gaming Meta)
```
✅ cachyos-gaming-meta            # CachyOS gaming package bundle
✅ cachyos-gaming-applications    # Gaming applications
✅ steam                          # Steam client
✅ lib32-*                        # 32-bit libraries for gaming
```

### Wine & Proton
```
✅ wine                           # Wine compatibility layer
✅ wine-cachyos-opt               # CachyOS optimized Wine
✅ proton-cachyos                 # CachyOS Proton
✅ proton-cachyos-slr             # CachyOS Proton SLR
✅ winetricks                     # Wine helper
✅ protontricks                   # Proton helper
✅ umu-launcher                   # Unified launcher
```

### Game Launchers
```
✅ heroic-games-launcher-bin      # (AUR) Epic/GOG launcher
✅ lutris                         # Game launcher
```

### Gaming Tools
```
✅ gamescope                      # Micro-compositor for gaming
✅ mangohud                       # Performance overlay
✅ lib32-mangohud                 # 32-bit MangoHUD
✅ goverlay                       # MangoHUD configurator
✅ vulkan-tools                   # Vulkan utilities
```

---

## MULTIMEDIA

### Image Viewers
```
✅ feh                            # Lightweight image viewer
❌ sxiv                           # Simple X image viewer
❌ imv                            # Wayland image viewer
```

### Image Tools
```
❌ spectacle                      # (CURRENT) KDE screenshot tool - REMOVE if no KDE
❌ maim                           # Screenshot tool
❌ slop                           # Screen region selector
❌ xcolor                         # Color picker
❌ imagemagick                    # Image manipulation
```

### Video Players
```
✅ mpv                            # Media player
❌ vlc                            # VLC media player
❌ vlc-plugins-all                # All VLC plugins
```

### Media Libraries
```
✅ gst-plugins-base               # GStreamer base plugins
✅ gst-plugins-good               # GStreamer good plugins
❌ gst-plugin-opencv              # OpenCV GStreamer plugin
❌ gstreamer-vaapi                # VA-API support
```

---

## PDF & DOCUMENT VIEWERS

```
❌ zathura                        # Minimal document viewer
❌ zathura-pdf-mupdf              # PDF support for zathura
❌ zathura-cb                     # Comic book support
```

---

## PACKAGE MANAGERS & AUR HELPERS

```
✅ paru                           # (CURRENT) AUR helper (Rust)
❌ yay                            # AUR helper (Go)
✅ archlinux-contrib              # Contrib scripts (checkupdates, etc)
```

---

## SECURITY & PRIVACY

```
✅ bleachbit                      # System cleaner
✅ ufw                            # Firewall
✅ fail2ban                       # Intrusion prevention
```

---

## MONITORING & SYSTEM TOOLS

```
✅ htop                           # Process viewer
✅ btop                           # Modern resource monitor
✅ bottom                         # Another TUI monitor
✅ gum                            # Glamorous shell scripts
✅ task                           # Task manager
✅ parallel                       # Run jobs in parallel
```

---

## BACKUP & SYNC

```
❌ syncthing                      # File synchronization
❌ cachyos-snapper-support        # Btrfs snapshot support
❌ snap-pac                       # Pacman snapshot hook
```

---

## MISCELLANEOUS

### System Services
```
✅ haveged                        # (CURRENT) Entropy daemon
✅ ntp                            # (CURRENT) Network time
✅ cloud-init                     # (CURRENT) Cloud initialization
✅ power-profiles-daemon          # (CURRENT) Power management
```

### Other Tools
```
✅ yad                            # (CURRENT) Dialog tool
✅ xdg-utils                      # (CURRENT) XDG utilities
✅ xdg-user-dirs-gtk              # (CURRENT) User directories
✅ xdg-desktop-portal             # Desktop portal
✅ xdg-desktop-portal-gtk         # GTK portal backend
✅ glow                           # Markdown renderer
✅ tealdeer                       # TLDR pages (command help)
✅ stow                           # Dotfile manager
```

---

## REMOVED FROM i3 BUILD (KDE/PLASMA SPECIFIC)

These were in the original KDE build - **will be removed** for i3:

```
❌ plasma-desktop                 # KDE Plasma desktop
❌ plasma-workspace               # KDE workspace
❌ plasma-nm                      # NetworkManager applet (KDE)
❌ plasma-pa                      # PulseAudio applet (KDE)
❌ plasma-integration             # Qt integration
❌ sddm                           # Display manager (will keep for i3)
❌ cachyos-themes-sddm            # SDDM themes
❌ cachyos-kde-settings           # KDE settings
❌ breeze-gtk                     # Breeze GTK theme
❌ kde-gtk-config                 # GTK config for KDE
❌ kscreen                        # Screen management
❌ polkit-kde-agent               # KDE polkit (replace with polkit-gnome)
```

---

## SUGGESTED ADDITIONS FOR i3WM

```
✅ lightdm                        # Lightweight display manager (alternative to SDDM)
✅ lightdm-gtk-greeter            # GTK greeter for LightDM
✅ nitrogen                       # Wallpaper setter
✅ picom                          # Compositor (for transparency)
✅ dunst                          # Notification daemon
✅ network-manager-applet         # NetworkManager tray icon
✅ pavucontrol                    # PulseAudio/PipeWire volume control
✅ arandr                         # GUI for xrandr
✅ polkit-gnome                   # Polkit agent for i3
✅ lxappearance                   # GTK theme switcher
✅ xfce4-power-manager            # Power management for i3
```

---

**NEXT STEPS:**
1. Review this file and mark packages you want
2. Remove lines or change ✅ to ❌ for packages you don't want
3. Tell me when you're done, and I'll build the final package list
4. I'll then configure i3wm and build the ISO
