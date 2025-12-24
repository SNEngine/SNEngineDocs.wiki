## What are Functions?

Functions in SNIL are reusable blocks of code that you can call multiple times from different places in your dialogue. Think of them as shortcuts that let you repeat common dialogue patterns without writing the same code over and over again.

## Basic Function Syntax

```
function {function_name}
[commands go here]
end
```

## How to Create a Function

To create a function, you start with the word `function` followed by the name you want to give your function. Then you write all the commands you want the function to execute. Finally, you end the function with the word `end`.

Example:
```
function greetCharacter
Nagatoro says Hello there!
Player says Hi back!
Nagatoro says How are you today?
end
```

## How to Use a Function

To use a function, you write `call` followed by the function name:

```
call greetCharacter
```

## Complete Example

Here's a complete example showing how to use functions:

```
function greetCharacter
Nagatoro says Hello there!
Player says Hi back!
Nagatoro says How are you today?
end

function goodbyeCharacter
Nagatoro says It was nice talking to you!
Player says See you later!
end

name: MainDialogue
Start
call greetCharacter
Nagatoro says Want to go for a walk?
call goodbyeCharacter
End
```

## Benefits of Using Functions

- **Save time**: Write code once, use it many times
- **Easy to update**: Change the function once, and all uses of it get updated
- **Organize your code**: Keep your dialogue neat and structured
- **Less errors**: Avoid typos when repeating the same dialogue

## Tips for Using Functions

1. Give your functions clear, descriptive names
2. Keep functions focused on one task
3. Use functions for dialogue that repeats in multiple places
4. Functions can call other functions too!