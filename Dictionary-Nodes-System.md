# Dictionary Nodes

Dictionary Nodes provide a way to work with key-value pair collections in the SNIL visual scripting system. They allow you to create, modify, and access dictionary data structures within your dialogue graphs.

## Overview

Dictionary nodes are specialized variable nodes that store collections of key-value pairs, similar to dictionaries in C#. They provide both data storage and access capabilities through dedicated nodes.

## Available Dictionary Types

The system supports various dictionary types based on key-value combinations:

- **String-Int Dictionary**: `StringIntDictionaryVariableNode` - Maps string keys to integer values
- **String-String Dictionary**: `StringStringDictionaryVariableNode` - Maps string keys to string values
- Additional generic types can be created following the same pattern

## Node Types

### Dictionary Variable Nodes
- **Purpose**: Store the dictionary data structure
- **Function**: Hold collections of key-value pairs
- **Examples**: `StringIntDictionaryVariableNode`, `StringStringDictionaryVariableNode`

### Get Dictionary Nodes
- **Purpose**: Retrieve values from a dictionary using a key
- **Function**: Access stored values by their keys
- **Examples**:
  - `Get String Int Dictionary Node` - Get integer values from string-keyed dictionary
  - `Get String String Dictionary Node` - Get string values from string-keyed dictionary

### Set Dictionary Nodes
- **Purpose**: Add or update key-value pairs in a dictionary
- **Function**: Store values in the dictionary using keys
- **Examples**:
  - `Set String Int Dictionary Node` - Set integer values in string-keyed dictionary
  - `Set String String Dictionary Node` - Set string values in string-keyed dictionary

## Usage in SNIL

Dictionary nodes can be used in SNIL scripts through the variable system. You can create dictionary variables and manipulate them using the appropriate nodes in your dialogue graphs.

## Data Structure

The system uses `DictionaryData<TKey, TValue>` to store individual key-value pairs internally. The dictionary maintains:
- A serialized list of `DictionaryData` items for persistence
- A runtime dictionary for fast access
- Start values for initialization

## Features

- **Type Safety**: Strongly typed key-value pairs prevent runtime errors
- **Serialization**: Dictionary data persists across sessions
- **Runtime Modification**: Add, update, and retrieve values during execution
- **Integration**: Works seamlessly with the existing variable and node systems

## Example Use Cases

- Storing player inventory (item name → quantity)
- Managing dialogue state (topic → status)
- Tracking game progress (quest → completion status)
- Managing character relationships (character → relationship value)

## Best Practices

- Use appropriate key types for your use case
- Initialize dictionary variables with default values when needed
- Consider memory usage for large dictionaries
- Use meaningful key names for better maintainability