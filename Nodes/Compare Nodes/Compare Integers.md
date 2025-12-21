## Compare Integers Nodes
The Compare Numbers Nodes (Integers, Floats, Doubles, Longs) compare two numeric values using various mathematical comparison operations and return the result as a boolean.

![](images/Pasted%20image%2020251221161240.png)

## Purpose
- Compare two numeric values of the same type
- Perform mathematical comparisons (greater than, less than, etc.)
- Control execution flow based on numeric conditions
- Implement mathematical decision logic

## Available Types
- **Compare Integers**: Compare integer numbers
- **Compare Floats**: Compare floating-point numbers
- **Compare Doubles**: Compare double-precision numbers
- **Compare Longs**: Compare long integer numbers

## Inputs and Outputs
- **A Input**: First numeric value to compare
- **B Input**: Second numeric value to compare
- **Type**: Comparison operation to perform (Equals, NotEquals, More, Lesser, etc.)
- **Result Output**: Boolean result of the comparison

## Available Comparison Types
- **Equals**: A equals B
- **NotEquals**: A does not equal B
- **More**: A is greater than B
- **Lesser**: A is less than B
- **LesserOrEquals**: A is less than or equal to B
- **MoreOrEquals**: A is greater than or equal to B

## Features
- **Mathematical Operations**: Supports various mathematical comparisons
- **Dynamic Values**: Inputs can be connected to other nodes for dynamic values
- **Type Safety**: Each node is specific to its numeric type
- **Conditional Flow**: Output can control conditional node execution

## Usage
1. Connect two numeric values of the same type to inputs A and B
2. Select the comparison type
3. The output will be true or false based on the comparison
4. Use the result to control conditional logic in your graph

## Example Use Cases
- Checking player health thresholds
- Comparing scores or statistics
- Validating numeric conditions
- Implementing mathematical logic