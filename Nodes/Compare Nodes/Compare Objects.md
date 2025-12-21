## Compare Objects Node
The Compare Objects Node compares two Unity objects to determine if they are the same object instance and returns the result as a boolean

![](images/Pasted%20image%2020251221161529.png)

## Purpose
- Compare two Unity objects for reference equality
- Determine if two object references point to the same instance
- Control execution flow based on object identity
- Implement object validation and matching logic

## Inputs and Outputs
- **A Input**: First Unity object to compare
- **B Input**: Second Unity object to compare
- **Type**: Comparison operation to perform (Equals, NotEquals)
- **Result Output**: Boolean result of the comparison

## Available Comparison Types
- **Equals**: A and B refer to the same object instance
- **NotEquals**: A and B refer to different object instances

## Features
- **Reference Comparison**: Compares object references, not content
- **Unity Object Support**: Works with any Unity object type
- **Dynamic Values**: Inputs can be connected to other nodes for dynamic values
- **Object Logic**: Provides reference-based comparison functionality
- **Conditional Flow**: Output can control conditional node execution

## Important Notes
- This compares object references, not object content
- Two different instances of the same asset will be considered different
- Only returns true if both inputs point to the exact same object in memory
- Will throw an error if either input is null

## Usage
1. Connect two Unity objects to inputs A and B
2. Select the comparison type (Equals or NotEquals)
3. The output will be true or false based on the comparison
4. Use the result to control conditional logic in your graph

## Example Use Cases
- Checking if two references point to the same character
- Validating object identity in pools
- Comparing game object references
- Implementing reference-based decision logic