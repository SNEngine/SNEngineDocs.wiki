The YAML Editor includes a powerful APK editing feature that allows users to directly edit localization files within Android APK packages. This feature enables translators to modify game text without requiring access to the original project files.

## Opening an APK

### Accessing the Feature
To open an APK for editing:
1. Go to the toolbar and select "Open APK"
2. Browse and select the APK file you want to edit
3. The editor will automatically extract the language files from the APK

### APK Structure Detection
The editor automatically detects language files in common Unity game locations:
- `assets/StreamingAssets/Language/`
- `StreamingAssets/Language/`
- `root/assets/StreamingAssets/Language/`
- `assets/Language/`

### Extraction Process
When you open an APK:
1. The editor creates a temporary extraction directory
2. All language files are extracted to the temporary location
3. The file structure is loaded into the editor's file panel
4. You can now edit the YAML files as you would with regular directory files
5. A notification confirms the APK has been loaded successfully

## Editing APK Content
Once an APK is loaded:
- All language files appear in the file panel
- You can open and edit files using the tabbed interface
- Changes are tracked in the editor (indicated by asterisks in tab names)
- Standard editing operations work as with regular files
- The language selector allows switching between different language packs in the APK

## Saving Changes Back to APK

### Preparing to Save
Before saving changes back to the APK:
1. Ensure all modified files are saved (the editor will prompt you)
2. Verify all changes are correct
3. The editor creates a backup of the original APK

### Saving Process
To save changes back to the APK:
1. Select "Save to APK" from the toolbar
2. Confirm that you want to overwrite the original APK
3. The editor shows progress as it rebuilds the APK
4. The updated APK replaces the original file

### Safety Features
The APK saving process includes several safety measures:
- Original APK is backed up before modification
- Progress is shown during the rebuild process
- If saving fails, the original APK is restored from backup
- Cancellation option is available during long operations

## Use Cases
This feature is particularly useful for:
- Translating games that are already distributed
- Modifying localization in commercial games
- Updating translations without access to source projects
- Creating fan translations for existing games
- Testing localization changes before finalizing