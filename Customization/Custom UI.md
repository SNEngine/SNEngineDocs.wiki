## Custom UI Elements
The SNEngine provides a powerful system for customizing user interface elements like the main menu, settings window, and other UI components. This system allows for complete visual and functional customization without modifying core engine files.

## How UI Customization Works
The system uses the Resource Loader's "Custom/" folder approach:
1. Create a "Custom" folder in your SNEngine/Resources directory
2. Add a "UI" subfolder within Custom
3. Place your custom UI prefabs in the Custom/UI folder
4. The engine will automatically use your custom versions instead of vanilla ones

## Customizable UI Elements
The following UI elements can be customized:

### Main Menu
- Path: Custom/UI/MainMenu
- Replace the main menu screen with your own design
- Must implement the IMainMenu interface
- Will be shown when returning to main menu after dialogues

### Settings Window
- Path: Custom/UI/SettingsWindow
- Customize the settings interface
- Must implement the ISettingsWindow interface
- Accessible from main menu and pause screen

### Other UI Elements
- Dialogue windows
- Pause screens
- Save/load interfaces
- Confirmation windows
- Any other UI components loaded through ResourceLoader

## Implementation Requirements
When creating custom UI elements:
- Maintain the same MonoBehaviour class on your prefab
- Keep the same interface implementations (IMainMenu, ISettingsWindow, etc.)
- Ensure all required components and references are properly set up
- Test functionality to ensure all features still work

## Folder Structure
```
Assets/
└── SNEngine/
    └── Resources/
        ├── UI/                 # Vanilla UI elements
        │   ├── MainMenu.prefab
        │   ├── SettingsWindow.prefab
        │   └── ...
        └── Custom/
            └── UI/             # Custom UI elements
                ├── MainMenu.prefab
                ├── SettingsWindow.prefab
                └── ...
```

## Benefits
- **Easy Customization**: Replace UI elements without code changes
- **Modding Friendly**: Support for user-created UI modifications
- **Safe Updates**: Core UI files remain untouched
- **Flexible Design**: Complete control over UI appearance and layout
- **Maintain Functionality**: Core functionality preserved while changing visuals

## Best Practices
- Keep the same component structure for compatibility
- Test all UI functionality after customization
- Consider different screen resolutions and aspect ratios
- Maintain accessibility features in your custom designs
- Document any changes made for future maintenance