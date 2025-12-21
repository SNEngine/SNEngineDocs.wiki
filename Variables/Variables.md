## Overview
Variables in SNEngine are implemented using the XNode visual scripting system. They allow you to store and manipulate data within your game, providing a flexible way to manage game state,, UI elements, and other dynamic content.

## Variable Types
SNEngine supports a wide range of variable types:

- **Basic Types**: bool, int, float, double, long, string, uint, ulong
- **Unity Types**: Vector2, Quaternion, Color, Transform
- **Unity Objects**: GameObject, Material, Sprite, AudioClip, Texture, Texture2D
- **Collections**: Arrays of all the above types

## How Variables Work
Variables are implemented as special XNode nodes that inherit from the `VaritableNode` base class. Each variable node has:
- A **name** that identifies it
- **GUID**: special id for variables and for [[Save System]]
- A **value** that can be changed during gameplay
- A **start value** that is set in the editor and restored when the game resets

## Creating Variables
To create a variable:
1. Right-click in an XNode graph
2. Select the appropriate variable type from the "Siphoin Unity Helpers/Variables" menu
3. Set a name for your variable
4. Set its initial value in the editor

![](images/Pasted%20image%2020251221144035.png)

![](images/Pasted%20image%2020251221144119.png)
## Using Variables in Text
Variables can be used in text through the text parser using the syntax from [[Text Parser]]
- `[Property=VariableName]` - for local graph variables
- `[GlobalProperty=VariableName]` - for global variables

## Setting Variable Values
You can change variable values using "Set" nodes:
- Each variable type has a corresponding Set node (e.g., SetIntNode, SetStringNode)
- Set nodes can connect to variables via drag-and-drop
- Values can be set directly or through input connections

## Variable Collections
SNEngine also supports collection variables (arrays):
- Collection variables can store multiple values of the same type
- Individual elements can be accessed by index
- Special operations are available for collections (get count, get by index, shuffle, etc.)

## Variable Lifecycle
- Variables maintain their values during gameplay
- When a graph completes execution, variables reset to their start values
- Global variables maintain their values across different graphs and scenes