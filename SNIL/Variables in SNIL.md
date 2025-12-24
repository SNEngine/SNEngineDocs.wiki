SNIL now supports variables - special containers that can store values like numbers, text, or true/false states. This allows you to create more dynamic and interactive dialogues.

## Setting Variables

Use the `set` command to create or update variables:

```
set [variable name] = [value]
```

## Examples:
```
set playerScore = 100
set playerName = "Hero"
set isGameActive = true
set playerHealth = 75.5
```

## Variable Types

The system automatically figures out what type of value you want to store:
- **Numbers without decimals** (like 100, 50) become whole numbers
- **Numbers with decimals** (like 75.5, 3.14) become decimal numbers  
- **Text in quotes** (like "Hello", "Player Name") becomes text
- **true or false** becomes a yes/no value

## Using Variables in Your Scripts

Variables can be used to make your dialogues more dynamic. Use the `[Property=VariableName]` syntax to insert variable values into text using  [[Text Parser]]

```
name: VariableExample
Start
set playerName = "Alex"
set playerScore = 0
Nagatoro says Welcome, [Property=playerName]! Your score is [Property=playerScore].
set playerScore = 100
Nagatoro says Great job, [Property=playerName]! Your score is now [Property=playerScore].
End
```

## Practical Uses

Variables are great for:
- Tracking player scores or progress
- Remembering player choices
- Creating dynamic dialogue that changes based on conditions
- Managing game state (is game over, is tutorial complete, etc.)

## Variable Naming Rules

- Variable names can contain letters, numbers, and underscores
- Names must start with a letter
- Don't use spaces in variable names
- Keep names descriptive (like `playerHealth` instead of `x`)

## Advanced Tips

- Variables persist throughout the dialogue session
- You can update a variable multiple times in the same script
- Variables can be used immediately after they're set in the same script
- Use meaningful names to make your scripts easier to understand and maintain