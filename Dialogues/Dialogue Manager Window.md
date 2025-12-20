## What is the Dialogue Manager Window?

The Dialogue Manager Window is a special tool in SNEngine that provides an organized way to create, manage, and access all the dialogue sequences in your visual novel. Think of it as your story management hub - a central place where you can see all your conversations, create new ones, and organize your narrative flow.

![](/images/Pasted%20image%2020251220152925.png)

## How to Access the Dialogue Manager

1. **Open Unity** with your SNEngine project
2. **Go to the menu bar** at the top of the Unity interface
3. **Select SNEngine → Dialogue Manager**
4. **The Dialogue Manager Window** will appear as a separate panel in Unity
5. **Window size**: The window has a minimum size of 500x400 pixels for optimal viewing

## Main Features of the Dialogue Manager

### 1. Create New Dialogue Section
- **Purpose**: Create new dialogue assets quickly
- **Location**: Top section of the window
- **Components**: Text field for name and "Create Asset" button
- **Default name**: "NewDialogue" (can be changed before creation)

### 2. Search Functionality
- **Purpose**: Find specific dialogues among many options
- **Location**: Below the creation section
- **Components**: Search text field and "Clear" button
- **Function**: Filters the dialogue list in real-time as you type

### 3. Dialogue List Display
- **Purpose**: Shows all available dialogue assets
- **Location**: Main scrolling area of the window
- **Organization**: Lists dialogues alphabetically, with special entry point first
- **Visual indicators**: Different colors and icons for different dialogue types

## Creating New Dialogues

### Step-by-Step Process
1. **Type a name** in the text field at the top (default is "NewDialogue")
2. **Click the "Create Asset" button**
3. **The new dialogue** will be created in the Resources/Dialogues folder
4. **Asset database** automatically refreshes to show the new item

## Understanding Dialogue List Items

### Visual Elements of Each Item
- **Icon preview**: Small thumbnail showing the dialogue structure
- **Name display**: Bold text showing the dialogue asset name
- **Path indicator**: Shows "Resources/Dialogues" location
- **Action buttons**: Various operations available for each dialogue

### Special Entry Point Dialogue
- **Name**: "_startDialogue" (automatically recognized)
- **Visual indicator**: Orange highlight and star icon
- **Purpose**: Designated starting point for your visual novel
- **Label**: Shows "[ENTRY POINT]" to identify its special function

## Available Actions for Each Dialogue

### Open
- **Button**: "Open" (50 pixels wide)
- **Purpose**: Opens the dialogue in the visual editor
- **Use**: Edit the conversation flow and content

### Play (Available during gameplay)
- **Button**: "Play" (45 pixels wide, green background)
- **Availability**: Only visible when the game is running
- **Purpose**: Test the dialogue directly from the manager
- **Function**: Runs the dialogue sequence immediately

### Rename
- **Button**: "Rename" (65 pixels wide)
- **Purpose**: Change the dialogue asset name
- **Function**: Opens rename interface for the selected dialogue

### Duplicate
- **Button**: "Duplicate" (67 pixels wide)
- **Purpose**: Create a copy of the selected dialogue
- **Use**: Make variations of existing conversations

### Delete
- **Button**: "Delete" (60 pixels wide, red background)
- **Purpose**: Remove the dialogue asset
- **Safety**: Confirmation dialog prevents accidental deletion

## Visual Organization

### Color Coding
- **Entry Point**: Light orange background for the start dialogue
- **Alternating Rows**: Light gray backgrounds alternate for readability
- **Action Buttons**: Color-coded for different functions (green for play, red for delete)

### Layout Structure
- **Left Column**: Icon and visual indicators
- **Middle Section**: Name and path information
- **Right Side**: Action buttons for management

## Search and Filter

### Using the Search Bar
- **Real-time filtering**: List updates as you type
- **Case-insensitive**: Finds matches regardless of capitalization
- **Clear button**: Quickly reset to show all dialogues
- **Efficient**: Quickly locate specific dialogues in large projects

## Best Practices for Dialogue Management

### 1. Naming Conventions
- Use descriptive names that indicate dialogue content
- Follow consistent naming patterns
- Avoid special characters that might cause issues
- Consider prefixing for organization (e.g., "Ch1_", "Ending_")

### 2. Entry Point Management
- Only one "_startDialogue" should exist
- Use this for your story's opening sequence
- Ensure it connects properly to your main narrative

### 3. Organization Strategies
- Group related dialogues by story section
- Use search to locate dialogues during development
- Regularly review and clean up unused dialogue assets

### 4. Testing Workflow
- Use the "Play" button to test dialogues during development
- Test in play mode to see actual dialogue behavior
- Verify connections and flow before finalizing

## Integration with Other Systems

### Visual Editor Connection
- "Open" button connects directly to the dialogue editor
- Seamless transition between management and editing
- Full visual scripting capabilities in the editor

### Runtime Testing
- "Play" button allows immediate testing during development
- Integrates with the DialogueService for runtime execution
- Resets game state before playing selected dialogue

## Tips for Success

- **Regular organization**: Keep dialogue names clear and descriptive
- **Use search**: Take advantage of the search functionality in large projects
- **Test frequently**: Use the Play button to test dialogues during development
- **Backup important work**: Before deleting dialogues, ensure they're not needed

The Dialogue Manager Window simplifies dialogue management by providing a centralized, visual interface that handles all the organizational details automatically, letting you focus on the creative aspects of story development.