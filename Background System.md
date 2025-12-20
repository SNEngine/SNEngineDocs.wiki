## What is the Background System?

The Background System in SNEngine is the feature that allows you to display and change background images throughout your visual novel. Think of it as your scene designer - it controls what the player sees in the background of your story, from beautiful landscapes to detailed room interiors.

## Key Concepts

### 1. Background Nodes
- **Think of them as "scene setters"**: Each time you want to change what appears in the background, you use a background node.
- **What they do**: Either show a new background image or clear the current background.
- **How they work**: They appear as boxes in your visual script that you connect to control when backgrounds change.

### 2. Background Images
- **What they are**: The actual pictures shown in the background of your scenes.
- **Format**: Usually sprites (2D images) that fill the screen.
- **Purpose**: Create the visual environment for your story.

### 3. Background Transitions
- **What they are**: Smooth animations that happen when changing from one background to another.
- **Examples**: Fade in/out, dissolve effects, slide transitions.

## Core Background Nodes

### Set Background Node
- **Purpose**: Shows a specific background image.
- **How to use**: 
  1. Drag the node into your visual script.
  2. Select the background image you want to display.
  3. Connect it to your story flow.


**Step 1: Adding the node to the graph**

![](images/Pasted%20image%2020251220160057.png)

**Step 2: Selecting the background sprite and settings**

![](images/Pasted%20image%2020251220160145.png)

![](images/Pasted%20image%2020251220160223.png)

**Step 3: Connecting the node to the dialogue flow**

![](images/Pasted%20image%2020251220160847.png)
### Clear Background Node
- **Purpose**: Removes the current background (shows a blank/transparent screen).
- **How to use**:
  1. Add the node to your script.
  2. Connect it where you want the background cleared.

![](images/Pasted%20image%2020251220160930.png)

## Background Effects and Animations

### Transition Effects
- **Fade**: Background gradually becomes visible or invisible.
- **Dissolve**: Background dissolves into the next image.
- **Slide**: Background moves on or off screen.

### Movement Effects
- **Pan**: Background moves horizontally or vertically.
- **Zoom**: Background scales in or out.
- **Shake**: Background shakes for dramatic effect.

## How the Background System Works

### The Basic Flow
1. **You select a background**: Using SetBackgroundNode, you choose an image.
2. **The system displays it**: The background appears on screen.
3. **Transitions happen smoothly**: Visual effects make changes look professional.

### Integration with Other Systems
- **Works with dialogue**: Backgrounds set the scene for conversations.
- **Supports save/load**: Background states are preserved when players save.

## Best Practices for Background Design

1. **Visual Consistency**: Keep backgrounds consistent with your story's art style.
2. **Story Enhancement**: Choose backgrounds that support your narrative.
3. **Technical Considerations**: Use appropriate image sizes and optimize for performance.
4. **Smooth Transitions**: Match transition effects to story pacing.

The Background System is designed to be intuitive for storytellers, focusing on the creative aspects of scene setting and visual storytelling.