## Session Management and Auto-Save
The YAML Editor includes robust session management and auto-save features to ensure work is preserved and productivity is maintained.

## Session Management

### Session Restoration
When the YAML Editor starts:
- It automatically restores the previous session from session.json
- Reopens previously open tabs with their content
- Restores the last viewed directory structure
- Maintains the previously selected language (if applicable)
- Preserves window size and position settings

### Session Data
The session includes:
- List of currently open YAML files
- Content of each open file (as long as it was saved)
- Current directory path and file selection
- Active language selection
- Window geometry and splitter positions
- Recent file history

### Session Persistence
Sessions are saved when:
- The application is closed normally
- The user explicitly saves the session
- Periodically during extended editing sessions
- Before critical operations that might affect stability

## Auto-Save Feature

### Configuration
The auto-save feature can be configured in the settings:
- Auto-save interval (in seconds) - default is typically 30 seconds
- Enable/disable toggle for the feature
- Option to include only modified files or all open files

### Auto-Save Process
- Saves all modified (dirty) files at the configured interval
- Only saves files that have been previously saved (have a file path)
- Preserves the undo/redo history during auto-save operations
- Shows notifications when auto-save occurs
- Continues operation even when the application is not in focus

### Benefits
Auto-save provides several advantages:
- Protection against data loss from unexpected crashes
- Reduced need for manual saving during intensive editing
- Peace of mind during long translation sessions
- Maintains work progress without interrupting workflow

## File Change Detection
The editor also includes:
- Detection of external changes to files
- Warning notifications when files are modified outside the editor
- Option to reload files that have changed externally
- Prevention of overwriting changes made by other tools or users

## Recovery Options
In case of application crashes:
- Session backup files are maintained (session.json.bak)
- Unsaved changes in the editor's text buffer may be recoverable
- Recent file history helps quickly return to important work
- The system attempts to restore the most recent stable session state