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