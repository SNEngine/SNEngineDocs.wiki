## Overview
The Character System is a core component of the SNEngine (Visual Novel Engine) that handles everything related to characters in your visual novel. It allows you to create, display, animate, and manage characters with various emotions and visual effects.

## What Characters Are
Characters are the people, creatures, or entities that appear in your visual novel. Each character can:
- Show different emotions (happy, sad, angry, etc.)
- Perform animations (move, fade, change color, etc.)
- Appear and disappear from the screen
- Be positioned on screen (left, right, center)

## Creating a Character
To create a character, use the Character Creator Window:
1. In the Unity editor, go to the menu "SNEngine > Character Creator"
2. The Character Creator window will open with three modes:
   - **Create New**: Create a character from scratch
   - **Edit Existing**: Modify an existing character
   - **Import Folder**: Create a character by importing sprites from a folder
3. Enter the character's name, description, and name color
4. Add emotion sprites to your character (explained below)

## Character Emotions
Characters can display different emotions by showing different images:
- Each emotion is represented by a sprite (image)
- Common emotions: Default, Happy, Sad, Angry, Surprised
- You can add as many emotions as needed
- When you show a character with a specific emotion, the matching image will appear

## Character Nodes (Actions)
The system uses "nodes" to control characters. Think of nodes as commands that tell characters what to do:

### Basic Character Actions
- **Show Character Node**: Makes a character appear on screen with a specific emotion

![](images/Pasted%20image%2020251221095837.png)

- **Hide Character Node**: Makes a character disappear from screen

![](Pasted%20image%2020251221095954.png)

- **Set Flip Character Node**: Flips a character horizontally (left to right or vice versa)

![](images/Pasted%20image%2020251221100110.png)

### Movement and Positioning
- **Move Character Node**: Moves a character to a specific position
- **Move Character By Direction Screen Node**: Moves a character left or right on screen

### Animation Effects
- **Fade**: Gradually make character more or less transparent
- **Move**: Slide character to a new position
- **Rotate**: Turn character around
- **Scale**: Make character larger or smaller
- **Set Color**: Change character's color/tint
- **Dissolve**: Make character appear/disappear with a dissolve effect
- **Black and White**: Convert character to black and white
- **Illumination**: Add lighting effects to character
- **Solid**: Apply solid color effects

### Special Effects
- **Celia**: Special animation effect (specific visual style)
- **Shake**: Make character shake for emphasis

## How It Works Behind the Scenes
- The **Character Service** manages all characters in your game
- Each character has a **Character Renderer** that handles the visual display
- When you use a node, it sends instructions to the Character Service
- The Character Service finds the right character and applies the requested effect

## Character Direction
Characters can face left or right:
- **Left**: Character faces to the left side of the screen
- **Right**: Character faces to the right side of the screen
- You can flip characters to change their facing direction

## Animation Parameters
Most animation nodes have these common settings:
- **Duration**: How long the animation takes (in seconds)
- **Ease**: How the animation progresses (smooth, fast start, slow end, etc.)
- **Value**: Intensity or target value for the effect (for fade, color, etc.)

## Best Practices for Non-Programmers
1. **Start Simple**: Begin with Show and Hide nodes before trying complex animations
2. **Use Emotions**: Create different emotion sprites for each character to make conversations more expressive
3. **Preview Often**: Test your character scenes frequently to see how animations look
4. **Layer Effects**: Combine multiple animation nodes to create complex character behaviors
5. **Name Clearly**: Give your characters clear names that match your story

## Common Use Cases
- **Character Introduction**: Show character with "Default" emotion
- **Emotional Changes**: Switch between emotions during dialogue
- **Character Movement**: Move characters between left/right positions
- **Special Effects**: Apply dramatic effects during important story moments
- **Scene Changes**: Hide all characters when changing backgrounds

## Troubleshooting
- If a character doesn't appear, check that the character asset is assigned in the node
- If animations seem stuck, make sure you're not skipping too quickly through dialogue
- If emotions don't change, verify that you've added emotion sprites to your character asset

This system provides a powerful but user-friendly way to bring your story characters to life in your visual novel, allowing for rich emotional expression and dynamic visual storytelling.

## More Information
For more details about the Character System, see the [[Character Creator Window]] page in the wiki.