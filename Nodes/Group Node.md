## Group Node
The Group Node is a decorator node that allows you to organize and categorize nodes in your visual scripts by grouping them together spatially

![](images/Pasted%20image%2020251221155031.png)

## Purpose
- Organize nodes into logical sections
- Visually separate different parts of your graph
- Group related functionality together
- Improve readability and maintainability

## Features
- **Spatial Grouping**: Groups nodes based on their position in the graph
- **Automatic Detection**: Automatically identifies which nodes belong to the group
- **Visual Container**: Acts as a visual container for related nodes
- **Organizational Tool**: Helps keep complex graphs organized

## How It Works
- Place the Group Node in your graph
- Position other nodes within the rectangular area of the Group Node
- The Group Node automatically detects and includes nodes within its bounds
- Nodes that fall within the group's position and size are considered part of the group

## Usage
- Create visual boundaries for different sections of logic
- Group related functionality together
- Separate different phases of execution
- Organize complex graphs for better understanding

## Important Notes
- Grouping is based on spatial position, not connections
- Nodes must be positioned within the Group Node's rectangular bounds
- The group includes nodes that are completely within its area
- Useful for organizing complex node networks