# Overview
The SNEngine node system is built on top of XNode, a Unity visual scripting solution. Nodes represent individual actions or data operations that can be connected together in graphs to create complex game logic flows. The system enables visual programming for creating story sequences, gameplay mechanics, and interactive elements.

## Architecture Components

### Base Node Classes
- **BaseNode**: Core node class that inherits from XNode's Node class
- **BaseNodeInteraction**: Abstract class for nodes that perform actions or interactions
- **AsyncNode**: Specialized node type that supports asynchronous operations and cancellation

### Node Categories

#### Audio Nodes
- Handle sound effects, music, and audio manipulation
- Examples: PlaySoundNode, PlayMusicNode, StopSoundNode, SetVolumeNode
- Can interact with the AudioService to control audio playback

#### Animation Nodes
- Control visual animations and transitions
- Examples: AnimationNode, ChangeColorNode, DissolveNode
- Support parameters like duration, easing, and target objects

#### Dialogue Nodes
- Manage conversation and text display
- Examples: DialogNode, HideDialogWindowNode
- Connect to dialogue system components

#### Character Nodes
- Handle character sprites, positions, and expressions
- Examples: CharacterNode subclasses
- Interact with CharacterService

#### Video Nodes
- Control video playback and display
- Examples: PlayVideoNode, StopVideoNode, ShowVideoNode
- Work with NovelVideoPlayer component

#### Global Variable Nodes
- Access and manipulate global variables
- Examples: GetGlobalVaritableNode<T>, GetGlobalIntNode, GetGlobalStringNode
- Connect to VaritablesContainerService

## Key Features

### Visual Scripting
- Graph-based programming interface
- Nodes connected through input/output ports
- Intuitive workflow for creating game logic

### Type Safety
- Generic implementations ensure type compatibility
- Compile-time checking for node connections
- Strong typing for data flow between nodes

### Asynchronous Operations
- Support for async/await patterns
- Cancellation support for long-running operations
- Non-blocking execution for better performance

### Data Flow
- Input/Output ports for passing data between nodes
- Port connections enable data transfer
- Return values from nodes via GetValue() method

### Integration
- Seamless integration with service system
- Access to engine services through NovelGame.Instance
- Consistent API across different node types

## Node Execution Model

### Execution Flow
1. Nodes are executed in graph-defined order
2. Input ports receive data from connected output ports
3. Execute() method performs the node's action
4. GetValue() method returns computed results to connected input ports

### Data Handling
- Nodes can have multiple input and output ports
- ConnectionType.Override allows overriding serialized values
- Port connections take precedence over serialized values

## Common Node Patterns

### Action Nodes
- Perform specific actions when executed
- Extend BaseNodeInteraction or AudioNode
- Often have side effects on the game state

### Data Nodes  
- Retrieve or compute values
- Extend BaseNode with generic implementations
- Return values through GetValue() method

### Async Nodes
- Handle long-running operations
- Extend AsyncNode for coroutine support
- Support cancellation and progress reporting

## Benefits
- Visual representation of game logic
- Rapid prototyping and iteration
- Non-programmer accessible development
- Modular and reusable components
- Integration with service system
- Type-safe data flow