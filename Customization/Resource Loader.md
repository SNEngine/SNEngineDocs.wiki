## Resource Loader System
The Resource Loader system provides a flexible way to load assets with built-in customization support. It allows developers and modders to replace default (vanilla) assets with custom versions.

## How It Works
The system follows a simple priority system:
1. First, it tries to load from the "Custom/" folder
2. If no custom version exists, it loads the vanilla asset
3. This allows for easy customization without modifying core files

## Load Custom Or Vanilla
The main method `LoadCustomOrVanilla<T>(string vanillaPath)` works as follows:
- Takes a vanilla path (e.g., "UI/MainMenu")
- Constructs a custom path by adding "Custom/" prefix (e.g., "Custom/UI/MainMenu")
- Attempts to load from the custom path first
- Falls back to the vanilla path if custom doesn't exist
- Returns the loaded asset of the specified type

## Load All Customizable
The `LoadAllCustomizable<T>(string vanillaPath)` method:
- Loads all assets of a given type from both vanilla and custom paths
- Combines them into a single array
- Custom assets can override vanilla assets with the same name
- Useful for loading collections of assets like dialogue options or menu items

## Benefits
- **Modding Support**: Easy to create custom versions of UI elements
- **Safe Updates**: Core assets remain untouched when custom versions exist
- **Flexible**: Can customize individual assets or entire systems
- **Performance**: No performance impact when no custom assets exist

## Usage Examples
- Custom main menu screens
- Modified settings windows
- Alternative UI themes
- Custom character sprites
- Different background images