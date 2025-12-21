## Overview
The Global Variables Container is a special graph asset that stores variables accessible throughout the entire game session. There is only one global variables container in the project, and it exists by default. It can be accessed through the Unity menu via SNEngine > Open Global Variables Window.

![](images/Pasted%20image%2020251221142251.png)

## Accessing the Global Variables Container
To open the global variables container:
1. Go to the Unity menu
2. Select SNEngine > Open Global Variables Window
3. The global variables container will open in the node editor

## Runtime Behavior
The global variables container operates as follows:
- Loaded automatically by the `VaritablesContainerService` at game start
- Maintains variable values across scenes and graph executions
- Provides access to global variables through the service system
- Variables reset to their initial values only when the game restarts

## Editor GUI Features
The Variable Container Graph has a custom editor that provides a specialized interface:

### Sidebar Panel
- A collapsible sidebar that shows all variables in the container
- Toggle visibility with the "<" or ">" button
- Displays variables in alphabetical order
- Alternating row colors for better readability
- Highlight effect when hovering over a variable

![](images/Pasted%20image%2020251221142450.png)

### Variable List
Each variable in the sidebar displays:
- A color strip representing the variable's color setting
- The variable's icon based on its type
- The variable's name
- Clicking on a variable focuses the editor view on that node

### Node Filtering
The editor only allows specific node types in the container:
- All VariableNode types and their derivatives
- Summary and Group nodes for organization
- SetVariable nodes for modifying values
- This restriction helps maintain the container's purpose as a global variable storage

## Integration with the System
- The container is loaded from Resources at runtime via `VaritablesContainerService`
- All variables in the container become globally accessible
- The container executes once at startup to build the variable collection
- The `ResetState()` method can reset all global variables to their initial values
- integrated with [[Save System]]