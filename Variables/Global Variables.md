## Overview
Global variables in SNEngine are variables that persist across different scenes, graphs, and throughout the entire game session. They are managed through the `VariableContainerGraph` and accessed via the `VariablesContainerService`.

## Global Variables Container
The global variables system consists of:
- **VariableContainerGraph**: An asset that stores all global variables
- **VariablesContainerService**: A service that manages and provides access to global variables
- **IContainerVariables**: Interface that defines the contract for variable containers

## How Global Variables Work
1. Global variables are stored in a special graph asset called `VariableContainerGraph`
2. This graph is loaded at runtime from the Resources folder (path: "VariableContainerGraph")
3. The `VariablesContainerService` initializes and manages access to these variables
4. Global variables maintain their values across scenes and different graph executions

## Creating Global Variables
To create global variables:
1. Access the global variables container through SNEngine > Open Global Variables Window
2. Add variable nodes to this graph (BoolNode, IntNode, StringNode, etc.)
3. Name each variable appropriately
4. Set initial values for each variable

## Accessing Global Variables
Global variables can be accessed in several ways:

### In Text Parser
Use the syntax `[GlobalProperty=VariableName]` in any text to substitute the global variable's value.

### In Code
Access global variables through the service:
```csharp
var variablesService = NovelGame.Instance.GetService<VariablesContainerService>();
var globalVariables = variablesService.GlobalVariables;
var myVariable = globalVariables["MyVariableName"];
```

### In Graphs using Get Global Variable Nodes
You can access global variables directly from any graph using specific Get Global Variable nodes:
- **Get Global Bool Node**: Get global bool variables
- **Get Global Int Node**: Get global int variables
- **Get Global Float Node**: Get global float variables
- **Get Global String Node**: Get global string variables
- **Get Global Material Node**: Get global Material variables
- **Get Global AudioClip Node**: Get global AudioClip variables
- **GetGlobalSpriteNode**: Get global Sprite variables
- **Get Global Texture Node**: Get global Texture variables
- **Get Global Texture 2D Node**: Get global Texture2D variables
- And many more for other types...

These nodes allow you to retrieve the value of global variables by connecting them to other nodes in your graph.

### In Graphs using Set Variable Nodes
You can modify global variables using Set Variable nodes:
- **Set Variable Node**: Base class for setting variable values
- Each variable type has a corresponding Set node (e.g., SetIntNode, SetStringNode)
- These nodes can target global variables by GUID or connection

## Global Variables vs Local Variables
- **Global Variables**: Persist across scenes and graphs, stored in VariableContainerGraph
- **Local Variables**: Specific to individual graphs, reset when the graph finishes execution

## Service Initialization
The `VariablesContainerService` automatically loads the global variables container during initialization:
- It looks for "VariableContainerGraph" in the Resources folder
- It executes the graph to build the variable collection
- It logs information about loaded variables for debugging

## Best Practices
- Use global variables sparingly; prefer local variables when possible
- Name global variables descriptively to avoid conflicts
- Organize global variables logically in the container graph
- Be mindful of memory usage with large collections
- Remember that global variables persist throughout the game session