## If Node
The If Node provides conditional execution in your visual scripts, allowing you to execute different branches of nodes based on a boolean condition.

![](images/Pasted%20image%2020251221155558.png)

## Purpose
- Execute different node paths based on a boolean condition
- Create branching logic in your visual scripts
- Implement decision-making in your game flow

## Inputs and Outputs
- **Condition Input**: Boolean value that determines which branch to execute
- **True Output**: Connected nodes execute when condition is true
- **False Output**: Connected nodes execute when condition is false

## Features
- **Visual Feedback**: Branches are highlighted in green (true) or red (false) during execution
- **Automatic Branch Selection**: Executes only the appropriate branch based on the condition
- **Delay Highlight**: Visual highlighting lasts for 3.2 seconds to show which branch was taken

## Usage
1. Connect a boolean value to the condition input
2. Connect nodes to the "True" output for when condition is true
3. Connect nodes to the "False" output for when condition is false
4. The node will automatically execute the appropriate branch

## Example Use Cases
- Player choice consequences
- Conditional dialogue paths
- Health-based game states
- Inventory item availability checks
- Game difficulty settings

![](images/Pasted%20image%2020251221155443.png)

![](images/Pasted%20image%2020251221155526.png)