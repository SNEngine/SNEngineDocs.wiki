## Compare Strings Node
The Compare Strings Node compares two text strings using various comparison operations and returns the result as a boolean.

![](images/Pasted%20image%2020251221161559.png)

## Purpose
- Compare two text strings
- Perform text-based comparisons in your visual scripts
- Control execution flow based on string conditions
- Implement text validation and matching logic

## Inputs and Outputs
- **A Input**: First string to compare
- **B Input**: Second string to compare
- **Type**: Comparison operation to perform (Equals, NotEquals, More, Lesser, etc.)
- **Result Output**: Boolean result of the comparison

## Available Comparison Types
- **Equals**: A equals B (case-sensitive)
- **NotEquals**: A does not equal B
- **More**: A is greater than B (alphabetically)
- **Lesser**: A is less than B (alphabetically)
- **LesserOrEquals**: A is less than or equal to B
- **MoreOrEquals**: A is greater than or equal to B

## Features
- **Text Operations**: Supports equality and alphabetical comparisons
- **Dynamic Values**: Inputs can be connected to other nodes for dynamic values
- **String Logic**: Provides text-based comparison functionality
- **Conditional Flow**: Output can control conditional node execution

## Usage
1. Connect two string values to inputs A and B
2. Select the comparison type
3. The output will be true or false based on the comparison
4. Use the result to control conditional logic in your graph

## Example Use Cases
- Checking player input against expected values
- Comparing character names or dialogue text
- Validating text-based conditions
- Implementing string-based decision logic