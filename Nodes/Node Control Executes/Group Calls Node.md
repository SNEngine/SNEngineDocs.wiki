## Group Calls Node
The Group Calls Node allows you to organize and execute a collection of operations as a single unit within your visual scripts.

![](images/Pasted%20image%2020251221155822.png)

## Purpose
- Group multiple operations together for organized execution
- Create named collections of related nodes
- Simplify complex node graphs by encapsulating operations
- Execute multiple nodes in sequence from a single point

## Inputs and Outputs
- **Operations Output**: Connect nodes that should be executed as a group
- **Name Field**: Optional name for the group (for organization)

## Features
- **Sequential Execution**: Executes all connected nodes in sequence
- **Group Organization**: Provides visual grouping of related operations
- **Named Groups**: Optional naming for better organization
- **Node Tracking**: Can determine if a specific node is part of the group

## Usage
1. Create a Group Calls Node and optionally name it
2. Connect the operations you want to execute as a group to the Operations output
3. When the Group Calls Node executes, it will run all connected nodes
4. Use multiple Group Calls Nodes to organize different sections of logic

## Example Use Cases
- Character setup sequences
- Game initialization procedures
- Cleanup operations
- Reusable operation sets
- Organizing complex game logic