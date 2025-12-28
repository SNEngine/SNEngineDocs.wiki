The SNIL Editor provides deep integration with Unity projects to enhance the workflow between writing and game development.
## Project Scanning

When you open a Unity project in the SNIL Editor:

### Dialogue Detection
- The editor scans for existing dialogue names in `.snil` and `.asset` files
- It looks specifically in `Assets/SNEngine/Source/SNEngine/Resources/Dialogues`
- If the specific path doesn't exist, it scans the entire project for dialogue files
- Detected dialogue names are cached for auto-completion

![](images/Pasted%20image%2020251228171920.png)

### Character Detection
- The editor scans for character names in `.asset` files
- It looks specifically in `Assets/SNEngine/Source/SNEngine/Resources/Characters`
- Character names are extracted from the `_name` field in asset files
- Detected character names are cached for auto-completion

![](images/Pasted%20image%2020251228172003.png)

## File Watching

The editor monitors project files for changes:

### Real-time Updates
- Monitors changes to SNIL files in real-time
- Updates character asset files when they change
- Automatically refreshes the dialogue cache when files change
- Shows notifications when external changes are detected

### Watching Directories
- Watches the dialogues directory for changes to `.snil` and `.asset` files
- Watches the characters directory for changes to character asset files
- If specific directories don't exist, watches the entire project for relevant files

## Auto-Completion

Based on project scanning, the editor provides:

### Dialogue Name Completion
- Suggests existing dialogue names when using `Jump To` commands
- Helps prevent typos in dialogue references
- Updates suggestions as new dialogues are added to the project

### Character Name Completion
- Suggests character names when writing dialogue lines
- Helps maintain consistency in character naming
- Updates suggestions as new characters are added to the project

### Command Autocompletion
- Provides autocompletion for SNIL commands when typing at the beginning of a line
- Shows available commands like `Show Background`, `Hide Character`, `Wait X seconds`, etc.
- Commands are loaded from the `snil_syntax.json` configuration file
- Autocompletion appears automatically after typing 1+ characters at the start of a line
- Supports all core SNIL commands including:
  - `Show Background {sprite}` - Displays a background image
  - `Hide Character {character}` - Hides a character from the scene
  - `Show {character} with emotion {emotion}` - Shows a character with a specific emotion
  - `Jump To {dialogue}` - Jumps to another dialogue
  - `Wait {seconds} seconds` - Pauses execution for specified time
  - `Print {message}` - Prints a debug message
  - `IF {condition}` - Conditional statement
  - `function {name}` - Function declaration
  - `End` - Ends the current function or dialogue
  - `Start` - Marks the start of a dialogue
  - `Show Variants {variants}` - Shows choice variants to the player
  - `Dialog On Screen {text}` - Displays dialog text on screen
  - `Play Sound {sound}` - Plays an audio file
  - `Clear Background` - Clears the current background
  - `Compare {a} {type} {b}` - Compares two values
  - `Error {message}` - Displays an error message

![](images/Pasted%20image%2020251228180029.png)

![](images/Pasted%20image%2020251228180107.png)