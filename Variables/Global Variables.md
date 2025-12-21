## Overview
Global variables in SNEngine are variables that persist across different scenes, graphs, and throughout the entire game session. They are managed through the `Varitable Container Graph` and accessed via the `VaritablesContainerService`.

## Global Variables Container
The global variables system consists of:
- **VaritableContainerGraph**: An asset that stores all global variables
- **VaritablesContainerService**: A service that manages and provides access to global variables
- **IContainerVaritables**: Interface that defines the contract for variable containers

## How Global Variables Work
1. Global variables are stored in a special graph asset called `VaritableContainerGraph`
2. This graph is loaded at runtime from the Resources folder (path: "VaritableContainerGraph")
3. The `VaritablesContainerService` initializes and manages access to these variables
4. Global variables maintain their values across scenes and different graph executions

## Creating Global Variables
To create global variables:
1. Create a new "VaritableContainerGraph" asset via Assets > Create > SNEngine > VaritableContainerGraph
2. Add variable nodes to this graph (BoolNode, IntNode, StringNode, etc.)
3. Name each variable appropriately
4. Set initial values for each variable
5. Save the asset as "VaritableContainerGraph" in a Resources folder

## Accessing Global Variables
Global variables can be accessed in several ways:

### In Text Parser
Use the syntax `[GlobalProperty=VariableName]` in any text to substitute the global variable's value.

### In Code
Access global variables through the service:
```csharp
var varitablesService = NovelGame.Instance.GetService<VaritablesContainerService>();
var globalVariables = varitablesService.GlobalVaritables;
var myVariable = globalVariables["MyVariableName"];
```

### In Graphs
Global variables can be accessed from any graph by connecting to them.

## Global Variables vs Local Variables
- **Global Variables**: Persist across scenes and graphs, stored in VaritableContainerGraph
- **Local Variables**: Specific to individual graphs, reset when the graph finishes execution

## Service Initialization
The `VaritablesContainerService` automatically loads the global variables container during initialization:
- It looks for "VaritableContainerGraph" in the Resources folder
- It executes the graph to build the variable collection
- It logs information about loaded variables for debugging

## Best Practices
- Use global variables sparingly; prefer local variables when possible
- Name global variables descriptively to avoid conflicts
- Organize global variables logically in the container graph
- Be mindful of memory usage with large collections
- Remember that global variables persist throughout the game session