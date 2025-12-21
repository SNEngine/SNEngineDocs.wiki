## Overview
The SNEngine Localization System provides comprehensive support for multi-language games, allowing developers to create games that can be easily translated and adapted for different regions and languages.

## Key Components

### Language Service
The core of the localization system is the LanguageService, which manages language switching, loading, and application throughout the game.

### Language Files Structure
Localization files are stored in the `StreamingAssets/Language/` folder with the following structure:
```
StreamingAssets/
└── Language/
    ├── en/           # English language files
    │   ├── ui.yaml   # UI text translations
    │   ├── characters.yaml  # Character name/description translations
    │   └── metadata.yaml    # Language metadata
    ├── fr/           # French language files
    ├── es/           # Spanish language files
    └── ...           # Other languages
```

## Creating Language Templates

SNEngine provides several editor tools to quickly generate language templates:

![](images/Pasted%20image%2020251221110622.png)

### Blank Language Template
- **Menu Path**: `SNEngine/Language/Generate Blank Language`
- **Purpose**: Creates a blank language template with no predefined translations
- **Usage**: Use this when starting a new language from scratch

### English Language Template
- **Menu Path**: `SNEngine/Language/Generate English Language`
- **Purpose**: Creates an English language template with default translations and flag
- **Usage**: Use this as a base for English localization

### German Language Template
- **Menu Path**: `SNEngine/Language/Generate German Language`
- **Purpose**: Creates a German language template with default translations and flag
- **Usage**: Use this as a base for German localization

### Russian Language Template
- **Menu Path**: `SNEngine/Language/Generate RU Language`
- **Purpose**: Creates a Russian language template with default translations and flag
- **Usage**: Use this as a base for Russian localization

All template generators use the underlying `GeneratorLanguage.Generate()` method to create properly structured language files in the StreamingAssets folder.

The template generators work by combining two YAML template files:
- **Base Template**: Keys and values are initially taken from `SNEngine/Resources/Editor/TextTemplates/ui_template.yaml`
- **Custom Template**: If `SNEngine/Resources/Editor/TextTemplates/custom_ui_template.yaml` exists in the project, its content is merged with the base template
- This allows developers to customize the default localization keys without modifying the base engine files

## Localization File Types

### UI Translations (ui.yaml)
Contains translations for all UI elements, buttons, and interface text. These are typically loaded into `UILocalizationText` components.

### Character Translations
Contains translations for character names, descriptions, and other character-related text.

### Metadata
Contains language-specific metadata such as language name, author, and version information.

## Localization Nodes

### Get Current Language Node
- **Purpose**: Retrieves the current language code selected by player (e.g., "en", "fr", "es")
- **Output**: Returns a string representing the current language code
- **Usage**: Use this node when you need to know which language is currently active

### Localization String Node
- **Purpose**: A special string node that supports localization
- **Interface**: Implements `ILocalizationNode` for localization support
- **Usage**: Use for strings that need to be localized

## UI Localization Components

### UI Localization Text
- **Purpose**: Automatically localizes TextMeshPro text based on the current language
- **Features**: 
  - Uses keys to look up translations
  - Supports text formatting with arguments
  - Includes fallback values
- **Usage**: Attach to TextMeshPro components that need localization

### Language Selection UI
- **Select LanguageButton**: A button component that opens the language selection window
- **Language ListV iew**: Displays available languages with flags
- **Language Select View**: Individual language selection item
- **Language Tooltip View**: Shows additional information about languages on hover

## Constants System
The `LocalizationConstants` class provides special constants that can be used in localization files:
- `%APPNAME%` - Replaced with the application's product name
- `%VERSION%` - Replaced with the application's version
- `%COMPANYNAME%` - Replaced with the company name

## Language Selection Process
1. Available languages are loaded from the manifest
2. Language flags are cached for performance
3. User can select a language from the UI
4. The system loads the appropriate YAML files for the selected language
5. All localized components are updated automatically

## Best Practices

### File Organization
- Keep language files organized in the StreamingAssets/Language/[code]/ structure
- Use consistent naming for translation keys across all language files
- Include metadata for each language pack

### Performance
- Cache language flags to avoid repeated loading
- Use the UILocalizationText component for automatic updates
- Preload commonly used translations

### Development Workflow
- Start with a default language (e.g., English) as your base
- Create translation keys that are descriptive and consistent
- Test language switching thoroughly
- Include fallback values for missing translations

## Integration with YAML
The localization system heavily relies on YAML files for storing translations. For more information about YAML format and usage in SNEngine, see the [[YAML]] documentation page.