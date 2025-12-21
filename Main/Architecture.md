## Introduction
SNEngine is a visual novel engine built on Unity that follows a modular architecture with service-oriented design patterns. The engine combines traditional service management with visual scripting capabilities through a node-based system.

## Core Architecture Layers

### 1. Foundation Layer
- **MonoBehaviour Components**: Unity GameObject-based components
- **ScriptableObjects**: Data-driven assets for configuration and content
- **Interfaces**: Contracts defining system interactions

### 2. Service Layer
- **Service System**: Centralized management of engine services
- **Singleton Pattern**: NovelGame.Instance as the main access point
- **Dependency Injection**: Services accessed through the service container

### 3. Logic Layer
- **Node System**: Visual scripting with XNode integration
- **Graph-Based Execution**: Flow-based programming paradigm
- **Asynchronous Operations**: Support for non-blocking operations

### 4. Presentation Layer
- **UI Components**: Dialogue windows, character sprites, backgrounds
- **Audio System**: Sound and music management
- **Animation System**: Visual effects and transitions

## Third-Party Libraries

### SharpYaml
- **Purpose**: YAML parsing and serialization library
- **Usage**: Used for data storage, configuration, and localization
- **Benefits**: Human-readable format, easy to edit, supports complex data structures
- **Integration**: Used for language files, game data, and configuration

### Newtonsoft.Json
- **Purpose**: JSON parsing and serialization library
- **Usage**: Used for data storage, save systems, and configuration
- **Benefits**: Fast serialization, wide compatibility, supports complex data structures
- **Integration**: Used for save data, game variables, and configuration files

### UniTask
- **Purpose**: Advanced asynchronous programming library for Unity
- **Usage**: Used for non-blocking operations, coroutines, and async programming
- **Benefits**: Better performance than Unity's coroutines, supports cancellation tokens, memory efficient
- **Integration**: Used throughout the engine for asynchronous operations, file loading, and network requests

## Main Architecture Components

### NovelGame (Singleton Manager)
- Central entry point for the engine
- Manages service and repository initialization
- Ensures single instance across scenes
- Provides global access to engine systems

### Service Container
- Holds and initializes all services
- Supports both built-in and custom services
- Handles service lifecycle management
- Enables service discovery and access

### Repository System
- Manages data persistence and storage
- Handles save/load functionality
- Stores game variables and state information
- Separates data concerns from business logic

### Node Graph System
- Visual scripting with XNode library
- Extensible node architecture
- Asynchronous operation support
- Type-safe data flow between nodes

## Design Patterns Used

### Singleton Pattern
- NovelGame.Instance provides global access
- Ensures single engine instance exists
- Persists across scene changes

### Service Locator Pattern
- Centralized service access through NovelGame
- Loose coupling between components
- Runtime service resolution

### Dependency Injection
- Services injected through the service container
- Reduces tight coupling between systems
- Enables easier testing and maintenance

### Observer Pattern
- Event-driven architecture
- Node execution triggers
- Service state changes

## Key Features

### Modularity
- Decoupled services with defined interfaces
- Independent node types with common base classes
- Extensible architecture through ScriptableObjects

### Visual Scripting
- Node-based logic creation
- Graphical representation of game flow
- Accessible to non-programmers

### Scalability
- Service container supports custom extensions
- Node system extensible through inheritance
- Repository pattern for data management

### Persistence
- Save/load system for game states
- Variable storage and retrieval
- Cross-session data preservation

## Integration Points

### Unity Engine
- MonoBehaviour integration for scene management
- ScriptableObject assets for configuration
- Unity's serialization system
- Standard Unity components and lifecycle

### Third-Party Libraries
- XNode for visual scripting
- DOTween for animations
- SharpYaml for data serialization
- Newtonsoft.Json for JSON operations
- UniTask for asynchronous operations
- Custom helper libraries

## Architecture Benefits

### Maintainability
- Clear separation of concerns
- Standardized access patterns
- Well-defined interfaces

### Flexibility
- Easy service replacement
- Custom node creation
- Configurable behavior

### Performance
- Efficient service access
- Optimized node execution
- Memory-efficient ScriptableObject usage

### Collaboration
- Visual scripting for designers
- Structured codebase for developers
- Clear system boundaries