## While Node
The While Node repeatedly executes a sequence of nodes while a specified condition remains true, creating a loop that continues until the condition becomes false.

![](images/Pasted%20image%2020251221161829.png)

## Purpose
- Execute nodes repeatedly while a condition is true
- Create conditional loops that continue until a specific state
- Implement waiting mechanisms that check for conditions
- Create continuous processes that stop when conditions change

## Inputs and Outputs
- **Condition Input**: Boolean value that determines if the loop should continue
- **Loop Output**: Connect nodes to execute while the condition is true

## Features
- **Conditional Execution**: Continues looping while condition is true
- **Async Processing**: Uses asynchronous execution to prevent blocking
- **Dynamic Condition**: Condition can be updated during loop execution
- **Loop Integration**: Connect subsequent nodes via the Loop port

## Usage
1. Connect a boolean condition to the input port
2. Connect nodes you want to repeat to the Loop output
3. The node will continue executing the connected nodes while the condition is true
4. When the condition becomes false, the loop stops

## Important Notes
- Be careful to ensure the condition will eventually become false
- The node uses async execution with delay to prevent infinite blocking
- The condition is checked continuously during execution

## Example Use Cases
- Waiting for player input
- Continuous health regeneration while player is alive
- Processing until a specific game state is reached
- Waiting for resources or conditions to change