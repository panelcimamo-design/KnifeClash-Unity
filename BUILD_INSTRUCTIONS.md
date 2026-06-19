# Knife Clash - Build Instructions

Complete guide to building the Knife Clash APK from the Unity project.

## Quick Start (5 Minutes)

1. Open project in Unity 2022.3.0f1
2. File → Build Settings → Android → Build
3. Wait 15-30 minutes
4. APK ready!

## Detailed Instructions

### Step 1: Install Prerequisites

#### Windows
```bash
# Download and install:
# 1. Unity 2022.3.0f1 from https://unity.com/download
# 2. Android SDK from https://developer.android.com/studio
# 3. Android NDK (latest) from Android Studio
# 4. Java JDK 11+ from https://www.oracle.com/java/technologies/javase-jdk11-downloads.html
```

#### macOS
```bash
# Using Homebrew
brew install openjdk@11
brew install --cask android-studio

# Download Unity from https://unity.com/download
```

#### Linux
```bash
sudo apt-get update
sudo apt-get install openjdk-11-jdk
sudo apt-get install android-sdk
sudo apt-get install android-ndk

# Download Unity from https://unity.com/download
```

### Step 2: Configure Android SDK

1. Open Android Studio
2. SDK Manager → SDK Tools
3. Install:
   - Android SDK Platform 34
   - Android SDK Platform 21
   - Android SDK Build-Tools 34.0.0
   - Android Emulator
   - Android SDK Platform-Tools

### Step 3: Open Project in Unity

```bash
# Navigate to project folder
cd KnifeClash-Unity

# Open with Unity
unity -projectPath .
```

Or use Unity Hub:
1. Click "Open Project"
2. Select `KnifeClash-Unity` folder
3. Wait for project to load

### Step 4: Configure Build Settings

1. **File → Build Settings**
2. **Select Android Platform**
   - Click "Android" in Platform list
   - Click "Switch Platform"
   - Wait for compilation

3. **Configure Player Settings**
   - **Edit → Project Settings → Player**
   - **Android Tab:**
     - Company Name: Knife Clash
     - Product Name: Knife Clash
     - Default Icon: Select icon
     - Minimum API Level: 21
     - Target API Level: 34
     - Graphics APIs: OpenGL ES 3.0, Vulkan
     - Scripting Backend: IL2CPP
     - Target Architectures: ARM64, ARMv7

4. **Configure Quality Settings**
   - **Edit → Project Settings → Quality**
   - Select "High" quality level
   - Set Anti-aliasing: 4x MSAA
   - Enable shadows

### Step 5: Build APK

#### Method 1: Development Build (Faster)
1. **File → Build Settings**
2. Check "Development Build"
3. Check "Script Debugging"
4. Click **Build**
5. Choose output folder
6. Build completes in ~15 minutes

#### Method 2: Release Build (Optimized)
1. **File → Build Settings**
2. Uncheck "Development Build"
3. Click **Build**
4. Choose output folder
5. Build completes in ~30 minutes

#### Method 3: Build and Run (Auto-Install)
1. **File → Build Settings**
2. Connect Android device via USB
3. Enable USB Debugging on device
4. Click **Build and Run**
5. APK builds and installs automatically

### Step 6: Install APK

#### Method 1: ADB (Command Line)
```bash
# Connect device
adb devices

# Install APK
adb install path/to/KnifeClash.apk

# Run app
adb shell am start -n com.knifeclash.game/.MainActivity
```

#### Method 2: Manual Installation
1. Transfer APK to Android device
2. Open file manager
3. Tap APK file
4. Tap "Install"
5. Grant permissions
6. Launch app

#### Method 3: Google Play (Distribution)
1. Create Google Play Developer account
2. Upload APK to Play Console
3. Configure store listing
4. Submit for review
5. Publish

## Build Troubleshooting

### Build Fails: "Android SDK not found"
```bash
# Set Android SDK path in Unity
Edit → Preferences → External Tools
Set Android SDK Path to your SDK location
```

### Build Fails: "Gradle build failed"
```bash
# Clear Gradle cache
rm -rf ~/.gradle/caches

# Rebuild
File → Build Settings → Build
```

### Build Fails: "Java version incompatible"
```bash
# Install Java 11
# Windows: Download from oracle.com
# macOS: brew install openjdk@11
# Linux: sudo apt-get install openjdk-11-jdk

# Set JAVA_HOME
export JAVA_HOME=/path/to/java11
```

### Build Fails: "Out of memory"
```bash
# Increase Java heap size
# Edit ProjectSettings/ProjectSettings.asset
# Find: m_AndroidMaxAspectRatio
# Increase available RAM
```

### APK Won't Install
```bash
# Check minimum API level
adb shell getprop ro.build.version.sdk

# If less than 21, update Android or use different device
```

### App Crashes on Launch
1. Check logcat: `adb logcat | grep KnifeClash`
2. Verify all scripts compiled correctly
3. Check for missing dependencies
4. Rebuild with Development Build enabled

## Performance Optimization

### For Slower Devices
1. **Edit → Project Settings → Quality**
   - Set to "Low" quality level
   - Disable shadows
   - Reduce draw calls

2. **File → Build Settings → Player Settings**
   - Target API: 29 (instead of 34)
   - Graphics: OpenGL ES 3.0 only

3. **In-game Settings**
   - Lower resolution
   - Reduce particle effects
   - Disable post-processing

### For Faster Builds
1. **Edit → Preferences → GI Cache**
   - Disable Global Illumination
2. **Assets → Reimport All** (first time only)
3. Use Development Build for testing

## Advanced Options

### Command Line Build
```bash
# Build APK via command line
unity -projectPath . \
  -executeMethod BuildScript.BuildAndroidAPK \
  -nographics \
  -batchmode \
  -quit
```

### Keystore Configuration (For Release)
1. **Edit → Project Settings → Player**
2. **Android Tab → Publishing Settings**
3. Create new keystore:
   - Keystore: path/to/keystore.jks
   - Alias: release
   - Password: your_password
4. Build release APK

### Custom Build Script
Create `Assets/Scripts/BuildScript.cs`:
```csharp
using UnityEditor;
using UnityEditor.Build.Reporting;

public class BuildScript
{
    public static void BuildAndroidAPK()
    {
        BuildReport report = BuildPipeline.BuildPlayer(
            new[] { "Assets/Scenes/MainMenu.unity", "Assets/Scenes/GameScene.unity" },
            "build/KnifeClash.apk",
            BuildTarget.Android,
            BuildOptions.None
        );
        
        if (report.summary.result == BuildResult.Succeeded)
        {
            UnityEngine.Debug.Log("Build succeeded!");
        }
    }
}
```

## Testing

### On Emulator
1. Android Studio → AVD Manager
2. Create virtual device (API 30+)
3. Launch emulator
4. File → Build and Run
5. Select emulator

### On Physical Device
1. Enable Developer Mode (tap Build Number 7 times)
2. Enable USB Debugging
3. Connect via USB
4. File → Build and Run
5. Select device

### Testing Checklist
- [ ] Game starts without crashes
- [ ] Menu navigation works
- [ ] Agent selection works
- [ ] Weapon selection works
- [ ] Game mode selection works
- [ ] Gameplay mechanics work
- [ ] Audio plays correctly
- [ ] Performance is smooth (60 FPS)
- [ ] No memory leaks
- [ ] Battery usage is reasonable

## Distribution

### Google Play Store
1. Create developer account ($25 one-time)
2. Create app listing
3. Upload APK/AAB
4. Add screenshots and description
5. Set price and regions
6. Submit for review (24-48 hours)

### GitHub Releases
1. Create release on GitHub
2. Upload APK file
3. Add release notes
4. Publish

### Direct Download
1. Host APK on web server
2. Share download link
3. Users install via file manager

## Support

For build issues:
- Check Unity version: 2022.3.0f1
- Check Android SDK: API 21-34
- Check Java version: 11 or higher
- Check disk space: 10GB minimum
- Check RAM: 8GB minimum

---

**Last Updated**: June 19, 2026  
**Version**: 1.0.0
