Switch nodes provide conditional execution control based on input values. They allow you to create branching logic in your node graphs, where execution follows different paths depending on the value provided to the node.

![](images/Pasted%20image%2020251228172223.png)
## Overview

Switch nodes are control flow nodes that evaluate an input value and execute different output branches based on matching predefined cases. If no case matches, execution continues through the default case output.

## Available Switch Node Types

The SNEngine provides Switch nodes for various data types:

- **Switch Integer Node**: Switch based on integer values
- **Switch Long Node**: Switch based on long integer values  
- **Switch Unsigned Integer Node**: Switch based on unsigned integer values
- **Switch Unsigned Long Node**: Switch based on unsigned long integer values
- **Switch Float Node**: Switch based on floating-point values
- **Switch Double Node**: Switch based on double-precision floating-point values
- **Switch String Node**: Switch based on string values
- **Switch Vector2 Node**: Switch based on Vector2 values
- **Switch Quaternion Node**: Switch based on Quaternion values

## How Switch Nodes Work

### Input
- **Value Input**: The value to be evaluated against the defined cases

### Outputs
- **Case Outputs**: Dynamically created output ports for each defined case
- **Default Output**: Executed when no case matches the input value

### Execution Flow
1. The node receives an input value
2. It compares the input value against each defined case
3. If a match is found, execution continues through the corresponding case output
4. If no match is found, execution continues through the default output
5. The matching branch is visually highlighted during execution for debugging

## Using Switch Nodes

### Adding Cases
1. Add a Switch node to your graph
2. Use the "+ Add Case" button in the node inspector to create new cases
3. Set the value for each case in the inspector
4. Connect output ports to define what happens for each case

### Visual Feedback
During execution, the active branch is highlighted in yellow for a short duration, making it easy to visualize the flow of execution in real-time.

## Example Usage

```
Input Value: 2
Case 0: Execute Path A
Case 1: Execute Path B  
Case 2: Execute Path C  ← This path will be taken
Default: Execute Path D
```

In this example, when the input value is 2, the node will execute the branch connected to "Case 2".

## Best Practices

- Use descriptive values for your cases to make the logic clear
- Always consider connecting the default output to handle unexpected values
- Use appropriate data types for your Switch nodes (e.g., Switch String for text comparisons)
- Test all possible cases to ensure proper behavior
- Consider using Switch nodes instead of multiple If nodes when you have several discrete values to check