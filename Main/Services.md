# Overview
The SNEngine service system provides a centralized way to manage and access different engine components and functionalities throughout the application lifecycle. Services are managed through a ServiceContainer and accessed via the NovelGame singleton instance.

## Architecture Components

### ServiceBase
- Abstract base class for all services (`ServiceBase : ScriptableObject, IService, IResetable`)
- Provides virtual methods for initialization and state reset
- Inherits from ScriptableObject, allowing for asset-based service storage

### IService Interface
- Marker interface that extends `IInitializable`
- Defines the contract that all services must follow
- Ensures all services have an `Initialize()` method

### ServiceContainer
- Manages collections of services as a ScriptableObject asset
- Loads services from resources and custom configurations
- Handles initialization of all registered services
- Provides type-safe access to services via generic `Get<T>()` method
- Supports state reset functionality for game state management

### IInitializable Interface
- Simple interface with an `Initialize()` method
- Ensures all initializable components follow the same pattern

## Key Features

### Singleton Access Pattern
- Services are accessed through `NovelGame.Instance.GetService<T>()`
- Ensures consistent access across the application
- Thread-safe singleton pattern implementation

### Initialization Order
- Services are initialized in the `Awake()` method of NovelGame
- ServiceContainer handles the initialization sequence
- Custom services loaded from resources are merged with default services

### State Management
- Services can implement state reset functionality through `IResetable` interface
- Supports game state restoration and clearing
- Used by `ResetStateServices()` method in NovelGame

## Common Service Types
- AudioService: Manages audio playback and mixing
- BackgroundService: Handles background image management
- CharacterService: Manages character sprites and positions
- DialogueService: Controls dialogue system and windows
- SaveLoadService: Handles saving and loading game states
- InputService: Manages player input processing

## Usage Pattern
```csharp
// Getting a service instance
var audioService = NovelGame.Instance.GetService<AudioService>();

// Using the service
audioService.PlaySound(audioClip);
```

## Benefits
- Loose coupling between systems
- Centralized service management
- Easy testing and mocking
- Consistent access pattern across the engine
- Support for custom service extensions