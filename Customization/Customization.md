## Customization System
The SNEngine customization system allows developers to modify and extend the default game elements without changing core engine files. This system provides flexibility for creating unique game experiences while maintaining compatibility with engine updates.

## Core Concepts
The customization system is built around the principle of "Custom/" folder override:
- Default assets are loaded from standard paths
- Custom assets in "Custom/" folder take priority
- This allows safe modification without touching core files
- Makes updates easier as core files remain unchanged

## Key Components
- **Resource Loader**: Handles the loading of assets with custom override support
- **UI Services**: Manage different UI elements that can be customized
- **Service Architecture**: Provides the framework for loading and managing customizable elements

## Types of Customizable Elements
- User interface elements (main menu, settings, dialogue windows)
- Sprites and visual assets
- Audio and video files
- Configuration and data files
- Any asset loaded through the ResourceLoader system

## Benefits
- **Modding Support**: Easy to create and distribute custom content
- **Safe Updates**: Core engine files remain untouched during updates
- **Flexible Design**: Complete control over visual and functional elements
- **Development Efficiency**: Rapid prototyping and design iteration
- **Community Creation**: Enables user-generated content and modifications