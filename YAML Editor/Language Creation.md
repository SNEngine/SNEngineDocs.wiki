## Language Creation Feature
The YAML Editor includes a powerful language creation tool that allows users to quickly generate new language translations based on existing templates.

## Creating a New Language

### Accessing the Feature
To create a new language:
1. Go to the toolbar and select "New Language"
2. The "Create New Language from Template" dialog will appear

### Dialog Fields
The creation dialog includes several important fields:

#### Language Code
- Enter a standard language code (e.g., "es" for Spanish, "fr" for French, "de" for German)
- Follows ISO 639-1 language code standards
- Used internally by the SNEngine localization system

#### Language Name
- Enter the display name for the language (e.g., "Spanish", "Français", "Deutsch")
- This name appears in the game's language selection UI
- Used in the metadata.yaml file for the language pack

#### Based on Language
- Select an existing language to use as a template
- All YAML files from the selected language will be copied
- Provides a starting point with existing translations
- Reduces translation workload by reusing common elements

#### Flag Image
- Optional: Select a flag image file for the language
- Supported formats: PNG, JPG, JPEG, GIF, BMP
- The flag will be displayed in the game's language selection UI
- If no flag is provided, a default icon will be used

## Language Structure
When a new language is created:
1. A new subdirectory is created in the localization root with the language code
2. All YAML files from the template language are copied to the new directory
3. The metadata.yaml file is updated with the new language information
4. The author field is automatically set to the current system user
5. If provided, the flag image is copied to the new language directory

## Use Cases
This feature is particularly useful for:
- Adding new language support to existing games
- Creating regional variations of existing languages
- Setting up translation projects with a consistent structure
- Maintaining uniform metadata across different language versions