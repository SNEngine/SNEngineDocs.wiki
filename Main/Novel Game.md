

## Overview
NovelGame serves as the main entry point and central hub for the SNEngine visual novel engine. It implements the singleton pattern to provide global access to services and repositories throughout the application. This MonoBehaviour component manages the initialization and lifetime of core engine systems.

## Key Components

### Singleton Pattern Implementation
- Static `Instance` property provides global access to the NovelGame instance
- Prevents multiple instances from existing in the scene
- Uses `DontDestroyOnLoad()` to persist across scene changes
- Properly handles duplicate instance cleanup

### Core Dependencies
- `ServiceContainer`: Manages and initializes all engine services
- `RepositoryContainer`: Manages data repositories and persistent storage
- `MonoStratup`: Component for startup initialization
- `UserDataSaver`: Handles user data persistence

### Interfaces Implemented
- `INovelGame`: Contract defining the core engine interface
- Provides standardized access methods for services and repositories

## Lifecycle Methods

### Awake()
- Implements singleton pattern to ensure only one instance exists
- Destroys duplicate instances if they exist
- Initializes both service and repository containers
- Sets up persistent game object that survives scene changes

## Public API

### GetService<T>()
- Generic method to retrieve services by type
- Type constraint ensures only ServiceBase derivatives can be retrieved
- Provides access to engine services like AudioService, CharacterService, etc.
- Usage: `var audioService = NovelGame.Instance.GetService<AudioService>();`

### GetRepository<T>()
- Generic method to retrieve repositories by type
- Type constraint ensures only RepositoryBase derivatives can be retrieved
- Provides access to data storage systems
- Usage: `var saveRepository = NovelGame.Instance.GetRepository<SaveRepository>();`

### ResetStateServices()
- Resets all services to their initial state
- Calls `ResetState()` on the ServiceContainer
- Useful for clearing screen or resetting game state
- Logs "Clear Screen" message via NovelGameDebug

## Attributes and Annotations
- `[RequireComponent(typeof(MonoStratup))]`: Ensures MonoStratup component exists
- `[RequireComponent(typeof(UserDataSaver))]`: Ensures UserDataSaver component exists
- `[SerializeField]`: Allows Unity editor serialization of private fields

## Integration Points
- Works with INovelGame interface for loose coupling
- Integrates with ServiceContainer for service management
- Connects with RepositoryContainer for data management
- Utilizes NovelGameDebug for logging and debugging

## Usage Examples
```csharp
// Accessing the singleton instance
var gameInstance = NovelGame.Instance;

// Getting a service
var dialogueService = NovelGame.Instance.GetService<DialogueService>();

// Getting a repository
var variableRepo = NovelGame.Instance.GetRepository<VariableRepository>();

// Resetting game state
NovelGame.Instance.ResetStateServices();
```

## Best Practices
- Always check if Instance is null before using it
- Use services through the NovelGame.Instance.GetService<T>() pattern
- Prefer dependency injection or service access over direct references
- Call ResetStateServices() when resetting game state
- Use the INovelGame interface for loose coupling when possible

## Architecture Role
- Central coordinator for engine systems
- Gateway to all major engine components
- Lifecycle manager for services and repositories
- Persistent state holder across scenes