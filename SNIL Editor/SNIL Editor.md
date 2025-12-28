# SNIL Editor

The SNIL Editor is a standalone Python application designed specifically for managing SNIL (Script Novel Intermediate Language) files in SNEngine projects. It provides a user-friendly interface for editing SNIL files used in the dialogue system, allowing developers and writers to efficiently work with narrative scripts without requiring deep technical knowledge of the underlying structure.

![](images/Pasted%20image%2020251228171523.png)

## Features

The SNIL Editor includes several features to enhance the writing and editing experience:

- **Syntax Highlighting**: Color-coded highlighting for different SNIL elements like comments, keywords, dialogue, and parameters
- **File Management**: Browse and manage SNIL files in your project directory
- **Tabbed Interface**: Work with multiple files simultaneously
- **Auto-save**: Automatic saving of changes to prevent data loss
- **Dialogue Map**: Visual representation of dialogue flow
- **Script Graph**: Visualization of the script structure
- **Project Integration**: Automatic scanning of dialogue and character files from your Unity project
- **File Watching**: Real-time monitoring of changes to SNIL files
- **Session Management**: Remember your open files and window layout between sessions

## Installation and Setup

The SNIL Editor is part of the SNEngineCodeEditor package. To use it:

1. Ensure you have Python installed on your system
2. Install the required dependencies using `pip install -r requirements.txt`
3. Run the editor using `python src/main.py`

## Interface

The SNIL Editor features a clean, dark-themed interface designed for efficient narrative work. The main window is divided into several key areas:

### File Panel
- **Folder Navigation**: Browse your project directory structure
- **File List**: View all SNIL files in your project
- **Search**: Find specific files quickly

### Editor Area
- **Syntax-highlighted text editor**: Edit SNIL content with color-coded syntax
- **Line numbers**: Navigate to specific lines easily
- **Auto-completion**: Suggestions for SNIL commands and dialogue names

### Dialogue Map Panel
- **Visual dialogue flow**: See the structure of your dialogue at a glance
- **Navigation**: Click on dialogue elements to jump to their location in the script

## Working with Projects

### Opening a Project
1. Use `File > Open Project` to select your Unity project directory
2. The editor will scan for SNIL files in the project
3. Dialogue and character names will be automatically detected and cached

### Creating New Files
1. Use `File > New` to create a new SNIL file
2. Save the file with a `.snil` extension
3. The new file will appear in the file panel

## Syntax Highlighting

The editor provides comprehensive syntax highlighting for SNIL files:

- **Comments**: Green color for `#` and `//` comments
- **Directives**: Blue color for `name:`, `Start`, and `End`
- **Keywords**: Orange color for commands like `Show Background`, `Wait`, etc.
- **Functions**: Cyan color for `function`, `call`, and `end`
- **Dialogue**: Light gray for dialogue text
- **Parameters**: Gold color for template parameters in curly braces `{}`
- **Character Names**: Gold color for character names in dialogue lines

## Project Integration

### Dialogue Detection
The editor automatically scans your Unity project for:
- Existing dialogue names defined in SNIL files
- Character names from character asset files
- This enables auto-completion and validation

### File Watching
When working with a project, the editor monitors:
- Changes to SNIL files in real-time
- Updates to character asset files
- Automatically refreshes the dialogue cache when files change

## Best Practices

- **Organize your files**: Group related dialogues in folders
- **Use descriptive names**: Name your dialogues clearly (e.g., `PlayerIntroduction`, `BeachScene`)
- **Comment complex sections**: Add comments to explain non-obvious logic
- **Save regularly**: Though auto-save is enabled, manual saves ensure your work is preserved
- **Validate syntax**: Check for syntax errors before importing into Unity