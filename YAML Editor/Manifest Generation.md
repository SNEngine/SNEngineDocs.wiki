## Language Manifest Generation
The YAML Editor includes automatic language manifest generation to help manage available languages in your SNEngine project.

## Purpose
The language manifest (language_manifest.json) is a crucial file that:
- Lists all available languages in the project
- Tells the SNEngine which languages can be selected by players
- Enables the language selection system to display available options
- Provides the foundation for the localization switching mechanism

## Generation Process
The manifest generation works by:
1. Scanning the root localization directory for subdirectories
2. Treating each subdirectory as a potential language pack
3. Creating a JSON structure with all found language codes
4. Saving the result as language_manifest.json in the root directory

## Manifest Structure
The generated manifest follows this format:
```json
{
    "Languages": [
        {
            "Code": "en"
        },
        {
            "Code": "ru"
        },
        {
            "Code": "es"
        }
    ]
}
```

## Automatic Regeneration
The manifest can be automatically regenerated when:
- A new language is created using the language creation tool
- Language directories are manually added or removed
- The project structure changes and needs to be reflected in the manifest

## Integration with SNEngine
The generated manifest file is read by the SNEngine's LanguageService at runtime to:
- Populate the language selection UI
- Validate available language options
- Initialize the localization system properly
- Ensure all language packs are properly recognized by the engine

## Best Practices
- Regenerate the manifest whenever you add or remove language directories
- Keep the manifest file in the same directory as your language subdirectories
- Verify the manifest contains all expected languages before building your game
- Use the "Generate Manifest" tool in the YAML Editor to ensure proper format