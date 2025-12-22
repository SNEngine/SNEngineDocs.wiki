## Overview

SNIL (Script Novel Intermediate Language) is a text-based scripting system for creating visual novel dialogues in Unity. It allows you to write dialogues using simple text files that automatically convert to node-based dialogue graphs.

## Why Use SNIL?

### Advantages over GUI-based editors:
- **Faster writing**: Write dialogues quickly using text instead of clicking through menus
- **Better version control**: Text files work perfectly with Git, allowing you to track changes and collaborate
- **Easy editing**: Search and replace, copy-paste, and text editing tools make large changes simple
- **Script organization**: Multiple dialogues in one file with clear structure
- **Reusability**: Functions allow you to reuse common dialogue patterns

### When to use SNIL vs GUI:
- Use SNIL for: Quick creation of dialogues with lots of text and conversations, main dialogues, complex story flows, team collaboration, version tracking
- Use GUI for: Visual debugging, simple interactions, quick prototyping

## Current Support Status

**Important Note**: The SNIL system is currently experimental and supports only a limited set of nodes. Not all nodes from the visual editor are available yet. More node types will be added in future updates to expand the system's capabilities.

## SNIL vs Ren'py

While both SNIL and Ren'py are used for creating visual novels, they have important differences:

### SNIL (SNEngine):
- **Unity-based**: Built specifically for Unity engine integration
- **Node-based**: Converts to visual node graphs in Unity
- **Simple syntax**: Designed to be easy to learn for Unity developers
- **Integrated**: Works directly with SNEngine's character and background systems
- **Limited scope**: Focused specifically on dialogue and scene transitions
- **Real-time preview**: Can see results immediately in Unity editor

### Ren'py:
- **Python-based**: Uses Python scripting language
- **Display-based**: Uses screen language for UI elements
- **Feature-rich**: Includes complex scripting, variables, save/load systems
- **Standalone**: Runs independently of Unity
- **Full-featured**: Complete visual novel engine with advanced features
- **Complex syntax**: More complex for beginners to learn

### Syntax Comparison

**SNIL Example:**
```
name: Greeting
Start
Show Background beachBackground
Nagatoro says Hello there!
Player says Hi Nagatoro!
Wait 2 seconds
Nagatoro says How are you doing today?
Jump To NextScene
End
```

**Ren'py Example:**
```
label start:
    scene bg beachBackground
    show nagatoro at left

    "Nagatoro says Hello there!"
    "Player says Hi Nagatoro!"

    $ renpy.pause(2.0)

    "Nagatoro says How are you doing today?"
    jump next_scene
```

The SNIL syntax is more direct and command-based, while Ren'py uses Python-based scripting with labels and scene management commands.

## Basic Structure

Every SNIL script follows this basic format:

```
name: DialogueName
Start
[dialogue content]
End
```

### Example:
```
name: Greeting
Start
Nagatoro says Hello there!
Player says Hi Nagatoro!
Nagatoro says How are you today?
End
```

## Working with Folders

SNIL supports importing entire folders of script files at once. This feature allows you to organize your scripts efficiently:

### Folder Import Feature:
- Go to `SNEngine/Import SNIL Folder` in the Unity menu
- Select a folder containing multiple `.snil` files
- The system will import all scripts in the folder automatically
- Each script in the folder will be processed individually
- Cross-references between scripts in the same folder work seamlessly

This is especially useful for organizing related scripts together or for batch importing when you have many interconnected dialogue files.

## Core Commands

### Character Dialogue
```
[Character Name] says [Text]
```
Example: `Nagatoro says Hello!`

### Backgrounds
```
Show Background [Background Name]
```
Example: `Show Background beachBackground`

### Scene Transitions
```
Clear Background
Hide [Character Name]
```

### Wait/Pause
```
Wait [number] seconds
```
Example: `Wait 2 seconds`

### Jumping Between Dialogues
```
Jump To [Dialogue Name]
```
Example: `Jump To NextScene`

## Multiple Dialogues in One File

You can create multiple interconnected dialogues using `---` separators:

```
name: FirstDialogue
Start
Nagatoro says Hello!
Jump To SecondDialogue

---

name: SecondDialogue
Start
Player says Hi back!
End
```

## Functions (Reusable Code Blocks)

Functions let you reuse common dialogue patterns:

```
function greetCharacter
Nagatoro says Hi there!
Player says Hello!
end

name: MainDialogue
Start
call greetCharacter
Nagatoro says Nice to meet you!
End
```

## Comments

Add comments to your scripts using `#` or `//`:
```
# This is a comment
name: CommentedScript

Start
Nagatoro says Hello!
// Comment
End
```

## Common Backgrounds and Characters

Based on your project, you can use:
- Backgrounds: `beachBackground`, `classBackground`
- Characters: `Nagatoro`, `Player`

## Importing Scripts

To import your SNIL script into Unity:
1. Go to `SNEngine/Import SNIL Script` in the Unity menu
2. Select your `.snil` file
3. The system will create dialogue graphs automatically

## Best Practices

1. **Keep dialogues focused**: Each dialogue should have a clear purpose
2. **Use descriptive names**: Name your dialogues clearly (e.g., `PlayerIntroduction`, `BeachScene`)
3. **Organize with functions**: Use functions for repeated dialogue patterns
4. **Test regularly**: Import and test your scripts often to catch errors early
5. **Comment complex sections**: Add comments to  explain non-obvious logic

## Troubleshooting

### Common Issues:
- **Unknown node errors**: Check that your command matches a valid template
- **Missing backgrounds**: Ensure background names match your assets exactly
- **Jump errors**: Make sure target dialogue names are spelled correctly
- **Character not showing**: Verify character names match your character system

### Validation:
The system checks your scripts before importing and shows detailed error messages if something is wrong.