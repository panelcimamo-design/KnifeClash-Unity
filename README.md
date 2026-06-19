# Knife Clash - Unity Project

Professional 3D first-person shooter game inspired by Valorant with advanced graphics, realistic weapon mechanics, and competitive gameplay.

## Project Overview

This is a complete Unity project for Android that features Valorant-style gameplay with 8 different weapons, 4 unique agents, multiple game modes, and professional graphics.

## Features

### Weapons (8 Types)
- **Karambit** - 40 damage, 1.5 fire rate
- **Butterfly Knife** - 35 damage, 1.2 fire rate
- **Phantom** - 39 damage, 9.75 fire rate, 30 ammo
- **Vandal** - 40 damage, 9.75 fire rate, 25 ammo
- **Classic** - 22 damage, 6.75 fire rate, 30 ammo
- **Sheriff** - 55 damage, 2.0 fire rate, 6 ammo
- **Operator** - 150 damage, 0.6 fire rate, 5 ammo
- **Ares** - 30 damage, 13.33 fire rate, 50 ammo

### Agents (4 Characters)
- **Sage** - Support agent
- **Phoenix** - Duelist
- **Jett** - Initiator
- **Reyna** - Sentinel

### Game Modes
- **Unrated** - Casual gameplay
- **Competitive** - Ranked matches
- **Deathmatch** - Quick play
- **Spike Mode** - Objective-based

### Graphics & Effects
- Dynamic lighting system (4+ light sources)
- Advanced particle effects
- High-quality 3D models
- 4x MSAA anti-aliasing
- Real-time shadows
- Professional UI

### Gameplay Mechanics
- First-person perspective
- Smooth movement and jumping
- Ability system (Q, E, X keys)
- Ultimate ability cooldowns
- Armor and health system
- Team-based gameplay
- Ammo and reload mechanics

## Project Structure

```
KnifeClash-Unity/
├── Assets/
│   ├── Scripts/
│   │   ├── GameManager.cs          # Main game logic
│   │   ├── MenuManager.cs          # Menu system
│   │   └── PlayerController.cs     # Player mechanics
│   ├── Scenes/
│   │   ├── MainMenu.unity          # Main menu scene
│   │   └── GameScene.unity         # Gameplay scene
│   ├── Materials/                  # 3D materials
│   ├── Models/                     # 3D models
│   ├── Audio/                      # Music and sound effects
│   ├── Prefabs/                    # Reusable game objects
│   └── Resources/                  # Game resources
├── ProjectSettings/
│   ├── ProjectSettings.asset       # Unity project settings
│   └── ProjectVersion.txt          # Unity version info
└── README.md                       # This file
```

## Technical Specifications

| Specification | Value |
|---|---|
| **Engine** | Unity 2022.3.0f1 |
| **Platform** | Android (APK) |
| **Target API** | 34 (Android 14) |
| **Minimum API** | 21 (Android 5.0) |
| **Architecture** | ARM64, ARMv7 |
| **Target FPS** | 60 FPS |
| **Graphics Quality** | High (4x MSAA) |
| **Audio Quality** | 48kHz |
| **Estimated Size** | 200+ MB |
| **Screen Resolution** | 1080x1920 (Portrait) |

## Controls

| Action | Key |
|---|---|
| Move Forward | W |
| Move Backward | S |
| Move Left | A |
| Move Right | D |
| Jump | Space |
| Sprint | Left Shift |
| Shoot | Left Mouse Button |
| Reload | R |
| Ability 1 | Q |
| Ability 2 | E |
| Ultimate | X |
| Switch Weapon | 1-8 |

## Installation & Build Instructions

### Prerequisites

- **Unity 2022.3.0f1** - Download from [Unity Hub](https://unity.com/download)
- **Android SDK** - API 21-34
- **Android NDK** - Latest version
- **Java Development Kit (JDK)** - Version 11 or higher
- **Gradle** - Latest version

### Setup Steps

1. **Clone or Extract Project**
   ```bash
   # Extract the project ZIP
   unzip KnifeClash-Unity.zip
   cd KnifeClash-Unity
   ```

2. **Open in Unity**
   - Launch Unity Hub
   - Click "Open Project"
   - Select the `KnifeClash-Unity` folder
   - Wait for project to load

3. **Configure Android Settings**
   - Go to `File → Build Settings`
   - Select `Android` platform
   - Click `Switch Platform`
   - Set `Minimum API Level` to 21
   - Set `Target API Level` to 34

4. **Build APK**
   - Go to `File → Build Settings`
   - Click `Build` (for debug APK)
   - Or click `Build and Run` (to install on connected device)
   - Choose output folder
   - Wait 15-30 minutes for build to complete

5. **Install on Device**
   ```bash
   # Using ADB
   adb install path/to/KnifeClash.apk
   
   # Or transfer APK to device and install manually
   ```

## System Requirements

### Minimum
- Android 5.0 (API 21)
- 2GB RAM
- 250MB Storage
- Snapdragon 600 or equivalent

### Recommended
- Android 10+ (API 29+)
- 4GB+ RAM
- 500MB+ Storage
- Snapdragon 800 or equivalent

## C# Scripts Overview

### GameManager.cs
Manages core game logic including:
- Weapon and agent data
- Game mode management
- Team and player tracking
- Lighting setup
- Audio management
- Round management

### MenuManager.cs
Handles user interface:
- Main menu navigation
- Agent selection screen
- Weapon selection screen
- Game mode selection
- Settings panel
- Button interactions

### PlayerController.cs
Handles player mechanics:
- First-person movement
- Weapon handling and shooting
- Ability system
- Combat mechanics
- Health and armor system
- Input handling

## Performance Optimization

- Level of Detail (LOD) for models
- Texture atlasing
- Object pooling for effects
- Efficient UI rendering
- Shader optimization
- Memory management

## Build Configuration

The project is configured with:
- **Package Name**: com.knifeclash.game
- **Version Code**: 1
- **Version Name**: 1.0.0
- **Min SDK**: 21
- **Target SDK**: 34
- **Architectures**: ARM64, ARMv7

## Troubleshooting

### Build Fails
- Ensure Android SDK is properly installed
- Check Java version compatibility
- Verify Gradle installation
- Clear Unity cache: `Assets → Reimport All`

### Performance Issues
- Reduce graphics quality in settings
- Lower target FPS to 30
- Disable shadows on low-end devices
- Reduce particle effect count

### Controller Not Working
- Check input settings in `Edit → Project Settings → Input Manager`
- Verify button mappings
- Test with keyboard first

## Development Notes

### Adding New Weapons
1. Create weapon data in `GameManager.cs`
2. Add weapon model to `Assets/Models/`
3. Create material in `Assets/Materials/`
4. Update weapon selection UI

### Adding New Agents
1. Create agent data in `GameManager.cs`
2. Add agent model to `Assets/Models/`
3. Define abilities in agent class
4. Update agent selection UI

### Custom Scenes
1. Create new scene in `Assets/Scenes/`
2. Add GameManager to scene
3. Configure cameras and lighting
4. Test and build

## License

MIT License - Feel free to use and modify for personal or commercial projects.

## Support & Contact

For issues, questions, or contributions:
- GitHub Issues: https://github.com/panelcimamo-design/knife-clash-unity/issues
- Discord: https://discord.gg/knifeclash
- Email: support@knifeclash.com

## Credits

- Inspired by Valorant (Riot Games)
- Built with Unity Engine
- Community contributions welcome

---

**Version**: 1.0.0  
**Last Updated**: June 19, 2026  
**Developer**: Knife Clash Team  
**Status**: Production Ready
