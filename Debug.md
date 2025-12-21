# SNEngine Debug System Documentation

## Overview
The SNEngine Debug System provides developers with a color-coded logging mechanism to help identify and troubleshoot issues during development. It extends Unity's built-in debugging capabilities with custom formatting and color coding.

## Debug Types
The system supports three types of debug messages:

### 1. Log Messages (`NovelGameDebug.Log()`)
- **Purpose**: General information and status messages
- **Color**: Teal (#29baa9)
- **Usage**: For routine information that doesn't indicate problems

### 2. Error Messages (`NovelGameDebug.LogError()`)
- **Purpose**: Critical issues and errors that need attention
- **Color**: Red (#e88e8e)
- **Usage**: For problems that affect functionality or prevent proper execution

### 3. Warning Messages (`NovelGameDebug.LogWarning()`)
- **Purpose**: Potential issues that may not immediately break functionality
- **Color**: Yellow (#bab529)
- **Usage**: For situations that might cause problems but don't stop break execution

## Format
All debug messages follow the format:
```
[SNEngine Message/Warning/Error] Your message content here
```

The system automatically applies the appropriate color based on the message type.

## Usage
To use the debug system in your code, call the appropriate method:

- `NovelGameDebug.Log("Your message here")` - for general information
- `NovelGameDebug.LogWarning("Your warning here")` - for potential issues
- `NovelGameDebug.LogError("Your error message here")` - for critical problems

## Node-Based Debugging
In addition to the code-based debugging system, SNEngine provides node-based debugging tools for visual scripting:

### Debug Node
The Debug Node allows you to output debug messages directly from your node graphs:
- **Purpose**: Output messages, warnings, or errors from node graphs
- **Node Color**: Gray (#3b3b3b)
- **Inputs**:
  - `TargetLog`: An Object to log (takes precedence if connected)
  - `Message`: A string message to log (used if _targetLog is not connected)
  - `LogType`: Specifies whether to log as Message, Error, or Warning
- **Usage**: Connect inputs to log different types of messages from your node graphs

![](images/Pasted%20image%2020251221101758.png)

### Error Node
The Error Node provides specialized error handling within node graphs:
- **Purpose**: Handle and log errors from within node graphs
- **Node Color**: Red (#992f2f)
- **Inputs**:
  - `Exception`: A NodeException to log (takes precedence if connected)
  - `Message`: A custom error message string
- **Features**:
  - Automatically logs error messages with node context
  - If an exception is provided, logs the exception message and originating node
  - If only a message is provided, logs a generic node error with the message
- **Output Format**: "Node error from node {node_name} ({node_GUID} Error Message: {message})" or "Node error: {message}"

![](images/Pasted%20image%2020251221101838.png)

## Benefits
- **Visual Clarity**: Color coding makes it easy to distinguish between message types at a glance
- **Consistency**: Standardized format for all SNEngine-related messages
- **Easy Identification**: Messages are clearly labeled as coming from SNEngine
- **Unity Integration**: Works with Unity's existing console system
- **Node Integration**: Debugging tools available directly in visual node graphs

## Best Practices
1. Use appropriate debug level - don't overuse error messages for minor issues
2. Include descriptive messages that help identify the source and nature of issues
3. Remember that debug messages help both developers and testers identify problems
4. Remove or reduce excessive logging in production builds to maintain performance
5. Use Debug Node for general debugging in node graphs
6. Use Error Node for handling specific error conditions in node graphs