# Installation Guide

This guide covers all installation methods for Eye Relax Reminder across Windows, macOS, and Linux platforms.

## 🪟 Windows Installation

### Method 1: Pre-built Installer (Recommended)

1. **Download the Installer**
   - Go to [[Releases](https://github.com/letsbegincode/eye-relax-reminder/releases)](https://github.com/letsbegincode/eye-relax-reminder/releases)
   - Download the latest `EyeRelaxReminder-Setup-x.x.x.exe`

2. **Run the Installer**
   - Double-click the downloaded `.exe` file
   - If Windows Defender shows a warning, click "More info" → "Run anyway"
   - Follow the installation wizard
   - Choose installation directory (default: `C:\Program Files\EyeRelaxReminder`)

3. **Post-Installation**
   - The app will launch automatically
   - Look for the eye icon in your system tray (bottom-right corner)
   - Right-click the icon to access settings

### Method 2: Portable Version

1. Download `EyeRelaxReminder-Portable-x.x.x.zip`
2. Extract to any folder
3. Run `EyeRelaxReminder.exe`
4. No installation required - perfect for USB drives

### Method 3: Build from Source

```bash
# Prerequisites: Node.js 16+ and Git
git clone https://github.com/letsbegincode/eye-relax-reminder.git
cd eye-relax-reminder
npm install
npm run package-win
```

## 🍎 macOS Installation

### Method 1: DMG Package (Recommended)

1. **Download and Mount**
   - Download `EyeRelaxReminder-x.x.x.dmg` from releases
   - Double-click to mount the disk image

2. **Install the App**
   - Drag `Eye Relax Reminder.app` to the Applications folder
   - Eject the disk image

3. **First Launch**
   - Open Applications folder
   - Right-click `Eye Relax Reminder.app` → "Open"
   - Click "Open" in the security dialog (first time only)
   - The app will appear in your menu bar (top-right)

### Method 2: Homebrew Cask

```bash
# Install via Homebrew (if available)
brew install --cask eye-relax-reminder
```

### Method 3: Build from Source

```bash
# Prerequisites: Xcode Command Line Tools, Node.js 16+
git clone https://github.com/letsbegincode/eye-relax-reminder.git
cd eye-relax-reminder
npm install
npm run package-mac
```

## 🐧 Linux Installation

### Method 1: AppImage (Universal)

1. **Download AppImage**
   - Download `EyeRelaxReminder-x.x.x.AppImage`
   - Works on most Linux distributions

2. **Make Executable and Run**
   ```bash
   chmod +x EyeRelaxReminder-*.AppImage
   ./EyeRelaxReminder-*.AppImage
   ```

3. **Optional: Desktop Integration**
   ```bash
   # Install AppImageLauncher for better integration
   # Ubuntu/Debian:
   sudo apt install appimagelauncher
   
   # Arch Linux:
   yay -S appimagelauncher
   ```

### Method 2: DEB Package (Debian/Ubuntu)

```bash
# Download the .deb file, then:
sudo dpkg -i EyeRelaxReminder-x.x.x.deb
sudo apt-get install -f  # Fix dependencies if needed
```

### Method 3: RPM Package (RedHat/Fedora)

```bash
# Download the .rpm file, then:
sudo rpm -i EyeRelaxReminder-x.x.x.rpm

# Or with dnf:
sudo dnf install EyeRelaxReminder-x.x.x.rpm
```

### Method 4: Snap Package

```bash
sudo snap install eye-relax-reminder
```

### Method 5: Build from Source

```bash
# Prerequisites vary by distribution
# Ubuntu/Debian:
sudo apt install nodejs npm git build-essential

# Arch Linux:
sudo pacman -S nodejs npm git base-devel

# Fedora:
sudo dnf install nodejs npm git gcc-c++ make

# Build:
git clone https://github.com/letsbegincode/eye-relax-reminder.git
cd eye-relax-reminder
npm install
npm run package-linux
```

## 🔧 Post-Installation Setup

### System Tray Configuration

**Windows:**
- The app appears in the system tray automatically
- If hidden, click the up arrow (^) to show hidden icons

**macOS:**
- The app appears in the menu bar
- If the menu bar is full, you may need to rearrange icons

**Linux:**
- Depends on your desktop environment
- **GNOME**: Install `gnome-shell-extension-appindicator`
- **KDE**: System tray should work by default
- **XFCE**: Enable "Status Notifier Plugin" in panel settings

### Permissions

Some systems may require additional permissions:

**macOS:**
- Allow notifications in System Preferences → Notifications
- Allow accessibility if prompted

**Linux:**
- Some distributions require notification permissions
- Check your desktop environment's notification settings

## 🚀 Updating

### Automatic Updates
- The app checks for updates automatically
- Notification appears when updates are available
- Follow the prompt to download and install

### Manual Updates
1. Download the latest version from releases
2. Install over the existing version
3. Your settings and preferences are preserved

## ❌ Uninstallation

**Windows:**
- Use "Add or Remove Programs" in Settings
- Or run the uninstaller from the installation directory

**macOS:**
- Drag the app from Applications to Trash
- Remove `~/Library/Application Support/EyeRelaxReminder` for complete cleanup

**Linux:**
- **AppImage**: Simply delete the file
- **DEB**: `sudo apt remove eye-relax-reminder`
- **RPM**: `sudo rpm -e eye-relax-reminder`
- **Snap**: `sudo snap remove eye-relax-reminder`

## 🔍 Troubleshooting Installation

### [Common Issues](https://claude.ai/chat/Common-Issues)

**"App is damaged" (macOS)**
```bash
# Remove quarantine attribute:
sudo xattr -rd com.apple.quarantine /Applications/Eye\ Relax\ Reminder.app
```

**"Missing dependencies" (Linux)**
```bash
# Install common dependencies:
# Ubuntu/Debian:
sudo apt install libgtk-3-0 libnotify4 libnss3 libatspi2.0-0 libdrm2 libxcomposite1 libxdamage1 libxrandr2 libasound2

# Fedora:
sudo dnf install gtk3 libnotify nss atk at-spi2-atk libdrm libXcomposite libXdamage libXrandr alsa-lib
```

**Antivirus False Positive (Windows)**
- Add the installation directory to your antivirus whitelist
- This is common with Electron applications

For more troubleshooting, see [Common Issues](Common-Issues) wiki page.