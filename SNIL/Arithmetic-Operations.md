SNIL supports arithmetic operations that allow you to perform mathematical calculations on variables within your dialogue scripts.

## Supported Operations

### Basic Arithmetic
- Addition: `variable + value`
- Subtraction: `variable - value` 
- Multiplication: `variable * value`
- Division: `variable / value`
- Modulo: `variable % value`

### Increment/Decrement
- Increment: `variable++`
- Decrement: `variable--`

### Compound Assignment
- Add and assign: `variable += value`
- Subtract and assign: `variable -= value`
- Multiply and assign: `variable *= value`
- Divide and assign: `variable /= value`
- Modulo and assign: `variable %= value`

## Syntax Examples

```
name: ArithmeticExample

Start

// Set initial values
set number = 5
set counter = 10
set multiplier = 3

// Test increment
number++

// Test decrement
counter--

// Test addition
number + 5

// Test compound assignment operations
number += 10
counter -= 3
multiplier *= 2

// End the dialogue
End
```

## How It Works

When arithmetic operations are processed:
1. The system finds the existing variable in the dialogue graph
2. Creates an appropriate arithmetic node (ArifmeticIntNode, ArifmeticFloatNode, etc.)
3. Connects the variable to the arithmetic node for data flow
4. Creates a SetVariable node to store the result back to the variable
5. Connects everything in the execution flow

## Variable Types Support

The arithmetic system supports various variable types:
- Integers (`IntNode` → `ArifmeticIntNode`)
- Floats (`FloatNode` → `ArifmeticFloatNode`)
- Long integers (`LongNode` → `ArifmeticLongNode`)
- Unsigned integers (`UintNode` → `ArifmeticuintNode`)
- Unsigned long integers (`UlongNode` → `ArifmeticulongNode`)

## Execution Flow

Arithmetic operations are integrated into the dialogue execution flow:
`Start` → `Previous Node` → `Arithmetic Operation` → `Set Variable` → `Next Node` → `End`

The arithmetic nodes perform calculations but don't interrupt the main execution flow - they work as data transformation nodes in the sequence.

## Notes

- Temporary arithmetic operations (like `variable + 5` without assignment) perform the calculation but don't store the result back to the variable
- Compound assignments (like `variable += 5`) both calculate and store the result
- The system properly handles variable type checking and validation
- Arithmetic operations follow the standard execution flow and connect to the End node when present