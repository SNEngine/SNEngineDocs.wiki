## Try-Catch Node
The Try-Catch Node provides exception handling capabilities in your visual scripts, allowing you to gracefully handle errors and exceptions.

![](images/Pasted%20image%2020251221155928.png)

## Purpose
- Catch and handle exceptions that occur during node execution
- Prevent crashes when errors occur
- Provide fallback behavior when operations fail
- Debug problematic node sequences

## Inputs and Outputs
- **Try Output**: Nodes that might throw exceptions
- **Catch Output**: Nodes that execute when an exception occurs
- **Finally Output**: Nodes that execute after try/catch (not fully implemented)
- **Exception Output**: Returns the caught exception object

## Features
- **Exception Capture**: Catches exceptions thrown by connected nodes
- **Error Recovery**: Executes catch branch when exceptions occur
- **Exception Details**: Provides access to exception information
- **Node Association**: Links exceptions to the specific node that caused them

## Usage
1. Connect potentially problematic nodes to the Try output
2. Connect error handling nodes to the Catch output
3. Optionally connect cleanup nodes to the Finally output
4. Access exception details through the exception output

## Example Use Cases
- Handling file loading errors
- Managing network request failures
- Graceful handling of invalid data
- Debugging problematic node sequences
- Providing fallback options when operations fail