## For Each Node
The For Each Node iterates through each element in a collection, executing a sequence of nodes for every item in the collection.

![](images/Pasted%20image%2020251221161937.png)

## Purpose
- Process each item in a collection or array
- Execute operations for every element
- Iterate through lists, arrays, or other enumerable types
- Apply the same logic to multiple items

## Inputs and Outputs
- **Enumerable Input**: The collection or array to iterate through
- **Output Element**: The current element being processed in each iteration
- **Loop Output**: Connect nodes to execute for each element

## Features
- **Collection Processing**: Automatically handles collection iteration
- **Element Access**: Current element available as output during each iteration
- **Type Flexibility**: Works with any enumerable collection
- **Loop Integration**: Connect subsequent nodes via the Loop port

## Usage
1. Connect an enumerable collection to the input port
2. Connect nodes you want to execute for each element to the Loop output
3. Access the current element in connected nodes through the output element
4. The node will iterate through all elements in the collection

## Example Use Cases
- Processing inventory items
- Applying effects to multiple characters
- Iterating through dialogue options
- Processing list of game objects
- Handling arrays of data