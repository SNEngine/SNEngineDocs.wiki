## For Node
The For Node executes a sequence of nodes a specific number of times, with access to a counter variable that increments or changes with each iteration.

![](images/Pasted%20image%2020251221161905.png)
## Purpose
- Execute nodes a predetermined number of times
- Process operations with a counter variable
- Implement counted repetition in game logic
- Create iterative calculations or effects

## Inputs and Outputs
- **N Input**: The target number that controls loop termination
- **Start Value Input**: The initial value for the counter
- **Compute Type**: Comparison type (Equals, NotEquals, Lesser, etc.) to determine when to stop
- **Arithmetic Type**: Operation to perform on counter (Increment, Decrement, Multiply, etc.)
- **Current Index Output**: The current counter value during each iteration

## Features
- **Flexible Counting**: Multiple comparison and arithmetic operations
- **Dynamic Values**: Inputs can be connected to other nodes for dynamic values
- **Counter Access**: Current iteration index available as output
- **Loop Integration**: Connect subsequent nodes via the Loop port

## Usage
1. Set the target number (N) and starting value
2. Choose the comparison and arithmetic operations
3. Connect nodes you want to repeat to the Loop output
4. Access the current index value in connected nodes
5. The loop executes until the comparison condition is no longer met

## Example Use Cases
- Repeating an action a specific number of times
- Iterating with a numeric counter
- Creating timed effects with count-based progression
- Processing indexed data arrays