## What is Text Parser?

Text Parser is a feature in the SNEngine that allows you to insert dynamic information into your game's text. Think of it as a smart find-and-replace tool that automatically fills in information while your game is running.

## Why is it useful?

Instead of hardcoding specific names, scores, or other information into your dialogue, you can use placeholders that get filled in automatically. This makes your game more flexible and allows for personalized experiences.

## How does it work?

When the game encounters special codes in your text, TextParser automatically replaces them with real information from your game. Here are the different types:

### Character Names
- **Code**: `[Character=characterName]`
- **What it does**: Replaces this code with the actual name of a character
- **Example**: If you write "Hello [Character=Alice]!", it might appear as "Hello Alice!" in the game

### Dialogue Graph Variables
- **Code**: `[Property=variableName]`
- **What it does**: Replaces this code with values specific to the current situation in your game
- **Example**: If you write "Your score is [Property=currentScore]", it might appear as "Your score is 150"

### Global Variables
- **Code**: `[GlobalProperty=variableName]`
- **What it does**: Replaces this code with game-wide values that stay consistent across scenes
- **Example**: If you write "Welcome to [GlobalProperty=gameTitle]", it might appear as "Welcome to Adventure Quest"

## Real-world examples

### Simple character dialogue:
Instead of writing: "Hi, my name is Sarah."
You can write: "Hi, my name is [Character=mainCharacter]."

This way, if the player changes the character's name in the game settings, it will automatically update in all dialogues.

### Dynamic stats display:
Instead of writing: "Your health is 80 points."
You can write: "Your health is [Property=healthPoints] points."

This will automatically show the current health value as it changes during gameplay.

### Personalized greetings:
Instead of writing: "Welcome back, Player!"
You can write: "Welcome back, [GlobalProperty=PlayerName]!"

This will show the player's custom name instead of a generic term.

## How it connects to dialogue boxes

When you create dialogue in your game, the system automatically processes any Text Parser codes it finds. So when a character speaks, their words are checked for these special codes and replaced with the appropriate values before being displayed to the player.

## Benefits for game creators

- **Flexibility**: Change character names, values, or other information once, and it updates everywhere
- **Personalization**: Create more engaging experiences by using player-specific information
- **Efficiency**: Avoid manually updating text every time a value changes in your game
- **Consistency**: Ensure that information displayed is always accurate and up-to-date

## Common use cases

- Displaying character names that players can customize
- Showing current scores, levels, or stats
- Creating dynamic quest updates ("You need [Property=remainingGems] more gems")
- Showing game settings ("Difficulty: [GlobalProperty=difficultyLevel]")
- Personalizing tutorial messages to feel more engaging

## Important notes

- The codes are case-sensitive, so make sure to match the exact spelling of your variables and character names
- If a code doesn't match any existing information in your game, it will appear unchanged in the text
- TextParser works automatically - you just need to include the codes in your text and make sure the corresponding data exists in your game