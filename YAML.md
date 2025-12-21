# SNEngine YAML Documentation

## What is YAML?
YAML (YAML Ain't Markup Language) is a human-readable data serialization format. It's commonly used for configuration files and data storage because of its simplicity and readability.

## Why is YAML Used in SNEngine?
- **Human-Readable**: Easy for developers and translators to read and edit
- **Hierarchical Structure**: Supports nested data structures
- **Simple Syntax**: Less cluttered than JSON or XML
- **Localization**: Perfect for storing language translations
- **Configuration**: Ideal for game settings and data

## YAML Syntax Example
Based on the ui.yaml file in the language system:

```yaml
# Simple key-value pairs
button_ok: OK
button_cancel: Cancel
settings: Settings

# Complex data structures
ability_3cc91cdb-8af8-48be-b768-cfdd37b72496_name: Fireball
ability_3cc91cdb-8af8-48be-b768-cfdd37b72496_desc: Summons a fireball and deals 25 damage to the enemy. Cooldown 4 turns.

# Lists (arrays) - though not shown in the example, YAML supports them:
# items:
#   - sword
#   - shield
#   - potion
```

## YAML in Localization
The SNEngine uses YAML files for localization, allowing games to support multiple languages by simply changing the language files. Each language has its own YAML file with the same structure but translated text. For more information about localization, see the [[Localization]] documentation page.

## YAML Nodes

### To YAML Node
- **Purpose**: Converts a Unity Object to YAML string format
- **Input**: A Unity Object to be serialized to YAML
- **Output**: A string containing the YAML representation of the object
- **Usage**: Use this node when you need to serialize an object to YAML format for storage or transmission

![](Pasted%20image%2020251221105741.png)
### From YAML Node
- **Purpose**: Converts a YAML string back to a Unity Object
- **Input**: A string containing YAML data
- **Output**: The deserialized Unity Object
- **Usage**: Use this node when you need to deserialize YAML data back to an object

![](images/Pasted%20image%2020251221105654.png)

## Integration with SNEngine
- **SharpYaml**: The library used by SNEngine for parsing and generating YAML files
- **Language Files**: Stored in StreamingAssets/Language/ folder
- **Data Storage**: Used for configuration and game data
- **Easy Editing**: Non-programmers can easily modify content

## Best Practices
- Use consistent indentation (spaces, not tabs)
- Keep key names descriptive and consistent
- Use comments to explain complex data structures
- Maintain the same structure across different language files
- Test localization files to ensure all keys are properly translated