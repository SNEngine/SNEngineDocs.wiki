## What Are Dialogue Nodes?

Dialogue Nodes are the fundamental elements you use to create conversations in your visual novel. Think of them as individual "speech bubbles" or "lines of dialogue" that you arrange to tell your story.

![](images/Pasted%20image%2020251220154808.png)
## Visual Representation

In the visual scripting interface, dialogue nodes appear as boxes that you connect together to form conversations and story sequences. Each box contains:
- The text that will be displayed
- Information about which character is speaking
- Settings that control how the text appears

## Creating Your First Dialogue Node

### Step 1: Adding a Node
- Right-click in your visual scripting area
- Select "Dialog" from the dialogue section
- A new dialogue box appears in your script

![](images/Pasted%20image%2020251220154926.png)

### Step 2: Writing the Dialogue
- Click on the dialogue node to select it
- In the node body, you'll see a text box
- Type what your character should say in this line
- The text area supports multiple lines for longer dialogue

![](images/Pasted%20image%2020251220155031.png)

### Step 3: Assigning a Character
- In the same inspector panel, you'll see a "Select Character" button
- Select the character who should speak this line
- The character's name will appear in the dialogue window when this node runs

![](images/Pasted%20image%2020251220155054.png)

## Understanding the Components

### The Text Field
- **Purpose**: Contains the actual words your character will say
- **Features**: Supports multiple lines, text formatting, and character expressions
- **Best Practice**: Keep lines readable (not too long for screen display)

### The Character Assignment
- **Purpose**: Determines who is speaking in this dialogue
- **Function**: Displays the character's name in their designated color
- **Importance**: Helps players follow who is talking in conversations

### Connection Points
- **Input**: Where other nodes connect TO this dialogue (what happens before)
- **Output**: Where this dialogue connects TO other nodes (what happens next)
- **Flow**: Creates the sequence of your story

## Common Use Cases

### Simple Character Speech
- Character says one line
- Connects to next part of story
- Most basic dialogue interaction

### Character-to-Character Conversation
- Character A speaks → Character B responds → Character A replies
- Each line is a separate dialogue node
- Easy to follow conversation flow

### Narrative Text
- Used for story narration
- Can be attributed to a "Narrator" character
- Same text display effects as character dialogue

## Advanced Features

### Text Formatting
- Supports special formatting tags
- Can include character emotions and expressions
- Text appears with typewriter effect by default

### Integration with Other Systems
- Can be combined with character position changes
- Works with background changes
- Integrates with choice systems for branching dialogue

## Tips for Non-Programmers

### 1. Story Flow
- Arrange nodes in the order you want the story to progress
- Connect them logically to create smooth narrative flow
- Test your dialogue sequence to ensure it makes sense

### 2. Character Consistency
- Always assign the correct character to each dialogue line
- Keep character voices consistent throughout the story
- Use character names to help players follow conversations

### 3. Text Considerations
- Write dialogue that's appropriate for the display size
- Consider how long text will take to read with the typewriter effect
- Make sure dialogue advances the story or develops characters

### 4. Visual Organization
- Arrange your nodes in a logical pattern in the visual editor
- Group related dialogue together for easier editing
- Use comments or labels to mark important sections

## Troubleshooting Common Issues

### Dialogue Not Showing
- Check that you have assigned a character to the dialogue
- Ensure the text field has content
- Verify that the dialogue node is connected properly in your sequence

### Wrong Character Speaking
- Review the character assignment in the node
- Make sure you selected the correct character from your character list
- Check that character assets are properly configured

The dialogue node system is designed to be intuitive for storytellers, focusing on the creative aspects of writing dialogue rather than technical implementation details.