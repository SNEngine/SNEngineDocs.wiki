# Session Management

The SNIL Editor includes robust session management and auto-save features to ensure work is preserved and productivity is maintained.

## Session Management

When the SNIL Editor starts:
- It restores the last session including open files and window layout
- Previously opened tabs are reopened with their content
- Window size and position are restored to the last state
- Current working directory is restored

When the editor closes:
- The current session is automatically saved
- All open files and their states are preserved
- Window geometry is saved for the next session

## Auto-Save Feature

The editor includes an auto-save feature that automatically saves your work at regular intervals:

- **Configurable Interval**: Set the auto-save interval in the settings (default is 30 seconds)
- **Automatic Saving**: All open files with changes are saved automatically
- **Status Preservation**: Files maintain their dirty state until manually saved or auto-saved

### Enabling/Disabling Auto-Save

To configure auto-save:
1. Go to `Settings > Editor Settings`
2. Check or uncheck the "Enable Auto-Save" option
3. Adjust the "Auto-Save Interval" as needed (in seconds)
4. Click "Apply" or "OK" to save the settings

## File Watching and Notifications

The editor also includes:
- **File Change Detection**: Monitors SNIL files for external changes
- **Warning Notifications**: Alerts when files are modified outside the editor
- **Auto-Refresh**: Updates the dialogue cache when project files change
- **Error Recovery**: Unsaved changes in the editor's text buffer may be recoverable