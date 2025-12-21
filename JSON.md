# SNEngine JSON Documentation

## Overview
JSON (JavaScript Object Notation) is a lightweight data-interchange format used extensively in SNEngine for data storage, configuration, and save systems. It's easy for humans to read and write, and easy for machines to parse and generate.

## JSON in SNEngine
JSON is used throughout SNEngine for:
- Save game data storage
- Configuration files
- Variable storage
- Node state persistence

## Example JSON Structure
Based on the progress.json save file:

```json
{
  "DateSave": "2025-12-20T13:28:41.5746649+05:00",
  "DialogueGUID": "f19daba5849f466",
  "Varitables": {},
  "GlobalVaritables": {
    "cb1c5296cb7948e": 0
  },
  "NodesData": {},
  "CurrentNode": "c9a0732f034e4d4"
}
```

### JSON Structure Explanation:
- **DateSave**: Timestamp of the save in ISO 8601 format
- **DialogueGUID**: Unique identifier for the current dialogue
- **Varitables**: Empty object for local dialogue variables
- **GlobalVaritables**: Object containing global game variables (example shows a variable with key "cb1c5296cb7948e" and value 0)
- **NodesData**: Empty object for node-specific data
- **CurrentNode**: GUID of the current node in the dialogue flow

## JSON Serialization
SNEngine uses Newtonsoft.Json for JSON serialization and deserialization. The system automatically handles complex data structures and maintains data integrity during save/load operations.

## Integration with Save System
JSON is the primary format for save game data. The SaveData class is serialized to JSON when saving and deserialized when loading. For more information about the save system, see the [[Save System]] documentation page.