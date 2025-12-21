## Overview
The SNEngine Save System provides comprehensive functionality for saving and loading game progress, including dialogue states, variables, and node data. The system uses JSON serialization to store game state information.

## Key Components

### SaveLoadService
The core service that manages saving and loading operations throughout the game.

### Save Data Structure
The system stores game state in the SaveData class, which contains:
- **Date Save**: Timestamp of when the save was created
- **Dialogue GUID**: The GUID of the current dialogue
- **Varitables**: Local variables for the current dialogue
- **GlobalVaritables**: Global game variables
- **Nodes Data**: Data specific to nodes that implement ISaveProgressNode
- **Current Node**: The GUID of the current node in the dialogue flow

### Save Providers
The system supports different storage mechanisms through the ISaveLoadProvider interface:
- **File Save Load Provider**: Saves to files in the local saves directory
- **PlayerPrefsSaveLoadProvider**: Saves to Unity's PlayerPrefs system

## Save System Nodes

### Autosave Node
- **Purpose**: Automatically saves the current game state
- **Usage**: Creates a save named "autosave" that can be used for quick recovery

## ISaveProgressNode Interface
The ISaveProgressNode interface is crucial for nodes that need to persist their state between saves and loads:
- **GetDataForSave()**: Returns data that should be saved for this node
- **SetDataFromSave()**: Restores node data when loading a save
- **ResetSaveBehaviour()**: Resets any save-related behavior when needed
- **GUID**: Unique identifier for the node instance

## Save System Workflow
1. Game state is collected from various systems
2. Node data is gathered from nodes implementing ISaveProgressNode
3. Data is serialized to JSON format
4. Preview image is captured using CameraSaver
5. Save file is written to the appropriate location

## CanSkip and Node Execution During Save Loading
When loading saves, the `CanSkip()` method in BaseNode plays an important role in restoring the game state via playback:
- **CanSkip() returns true**: The node will be skipped during playback after loading. This is primarily used for narrative elements, such as dialogue lines, that should not be re-displayed to the player during the state restoration process. This applies to nodes that precede the current node.
- **CanSkip() returns false**: The node will execute normally (in the background) during the loading process. This is critical for logic-heavy nodes (like variable assignments) or scene-setting nodes (like sprite positioning or background music) that must run to ensure the visual and technical state of the game is correct upon resumption.

This mechanism ensures a balance between a clean loading experience and technical accuracy. While dialogue is skipped to reach the saved point quickly, logic and essential scene setup nodes are re-executed to maintain consistency. The CanSkip behavior specifically affects nodes that come **before** the CurrentNode in the sequence.

## Integration with JSON
The save system heavily relies on JSON for data serialization. For more information about JSON format and usage in SNEngine, see the [[JSON]] documentation page.