## Before You Start

The SNEngine dialogue system is designed to be intuitive for storytellers. You don't need programming knowledge to create engaging conversations and narrative sequences. This guide will walk you through the basics step by step.

**Important Note**: Dialogue display is separate from character display in SNEngine. Creating a dialogue node with a character will only show the character's name and text in the dialogue box. To show characters visually on screen (with emotions, positions, animations), you need to use the Character System. For more information about displaying characters visually, see the [[Character System]] documentation.

## Your First Dialogue: Step-by-Step

### Step 1: Create a Character
1. **In the Unity Project window**, right-click where you want to store your assets
2. **Select Create → SNEngine → Character Creator**
3. **Name your character** (e.g., "Alice")
4. **Set a color** for their name (e.g., blue for Alice)
5. **Add any description** you want to keep track of

### Step 2: Create Your Dialogue Graph
1. **Open the Dialogue Manager Window** by going to the menu: `SNEngine → Dialogue Manager`
2. **In the Dialogue Manager window**, you'll see a field labeled "Create"
3. **Type your desired dialogue name** in the text field (e.g., "OpeningScene")
4. **Click the "Create Asset" button** to create your new dialogue graph
5. **The new dialogue asset** will be created in the Resources/Dialogues folder

### Step 3: Add Your First Dialogue
1. **Double-click your new graph** to open the visual editor
2. **Right-click** in the empty space
3. **Select DialogNode from the Dialogue section**
4. **Click on the new node** to select it
5. **In the Inspector panel**, you'll see options for this dialogue

### Step 4: Write Your Character's First Words
1. **Find the "Character" field** in the Inspector
2. **Click the circle** to select your character (Alice)
3. **Find the "Text" field** below it
4. **Type what your character should say** (e.g., "Hello there! Welcome to my story.")
5. **The dialogue window will automatically appear** when this runs

## Understanding the Basic Flow

### Creating a Simple Conversation
```
[Narrator: "It was a bright sunny day."] → [Alice: "I'm so glad you're here!"] → [Bob: "Yes, let's begin our adventure!"]
```

Each box (node) represents one line of dialogue or narration. You connect them by dragging from one to the next.

### Connecting Dialogue Nodes
1. **Select your first dialogue node**
2. **Look for the small dot** on the right side of the box
3. **Click and drag** to your next dialogue node
4. **This creates a connection** showing the story flow

## Common Dialogue Scenarios

### Scenario 1: Simple Character Introduction
1. **Create a character** (e.g., "Sarah")
2. **Add a Dialogue Node** with text like "Hi, I'm Sarah!"
3. **Assign Sarah to the node**
4. **Connect to next story element**

### Scenario 2: Character-to-Character Conversation
1. **Create two characters** (e.g., "Tom" and "Jerry")
2. **Add Dialogue Node 1**: Tom speaks ("Hello Tom!")
3. **Add Dialogue Node 2**: Jerry responds ("Hi Jerry!")
4. **Connect the nodes** to create conversation flow
5. **Notice how names appear in different colors**

### Scenario 3: Narrative with Character Dialogue
1. **Add a Dialogue Node** without a character for narration ("The sun was setting...")
2. **Add another node** with a character speaking
3. **Connect them** to blend narration with dialogue

## Making Dialogue More Engaging

### Text Effects and Pacing
- **Text appears gradually** like a typewriter - no extra setup needed
- **Players can click** to skip to full text if they prefer
- **Text speed** can be adjusted for dramatic effect
- **Easy to read** with good contrast and sizing

### Character Personality
- **Use character colors** consistently so players know who is speaking
- **Match dialogue** to character personality
- **Consider emotions** - different expressions for different moods
- **Keep voices distinct** between different characters

## Troubleshooting Common Issues

### Problem: Dialogue doesn't appear
- **Check**: Did you assign a character to the dialogue node?
- **Check**: Does the text field have content?
- **Check**: Is the dialogue node connected in your sequence?

### Problem: Wrong character speaking
- **Check**: Did you select the correct character in the node?
- **Check**: Does your character asset exist and is properly configured?

### Problem: Character not showing visually
- **Note**: Dialogue nodes only show text in the dialogue box
- **Solution**: Use Character System nodes to display characters visually on screen
- **Reference**: See the [[Character System]] documentation for visual character display

### Problem: Text appears all at once
- **Note**: This is normal when players click to skip
- **Solution**: The typewriter effect works by default, clicking just skips it

### Problem: Can't tell who is speaking
- **Solution**: Make sure each character has a distinct name color
- **Solution**: Keep character names consistent throughout

## Tips for Success

### 1. Start Simple
- Begin with basic character dialogue
- Focus on writing good conversations first
- Add complex features after you're comfortable

### 2. Organize Your Assets
- Keep all character assets in one folder
- Name your dialogue graphs logically
- Use consistent naming conventions

### 3. Test Frequently
- Playtest your dialogue often
- Check that conversations flow naturally
- Verify that character identification is clear

### 4. Plan Ahead
- Consider your character cast before starting
- Think about dialogue flow before creating nodes
- Plan emotional expressions in advance

## Next Steps

Once you're comfortable with basic dialogue:
- Try adding character emotional changes
- Experiment with different text speeds
- Combine dialogue with background changes
- Explore choice systems for branching conversations
- Integrate visual character display using the Character System

The dialogue system is built to support your creativity as a storyteller, handling all the technical details automatically so you can focus on crafting engaging conversations and narratives.