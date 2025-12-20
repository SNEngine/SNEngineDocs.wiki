

## What are Start and Exit Nodes?

Start and Exit Nodes are special nodes in SNEngine that control the beginning and end of individual story segments or graphs. Think of them as the "bookends" of each narrative section - the Start Node marks where a specific story segment begins, and the Exit Node determines where it ends by returning the player to the main menu.

## Start Node: The Beginning of Your Story Segment

### What is the Start Node?
- **Purpose**: Marks the entry point of a specific dialogue graph
- **Function**: Defines where this particular story segment begins
- **Special Role**: The first node that executes when players enter this part of your story
- **Graph Specific**: Each dialogue graph can have its own Start Node

### How to Use the Start Node

**Create the Graph**: When you create a new dialogue graph using the Dialogue Manager

![](Pasted%20image%2020251220170143.png)

**Designate Start Point**: Connect your story flow to indicate where this segment begins

![](images/Pasted%20image%2020251220170312.png)

**Naming Convention**: Often named "_startDialogue" to identify it as the entry point
**Connection**: Connect your story elements to this node to begin the segment

### Key Features
- **Segment Entry**: Where the specific story segment begins
- **Graph Identification**: The system recognizes it as a starting point within its graph
- **Visual Indicator**: May appear with special highlighting in the Dialogue Manager
- **Modular Function**: Allows for multiple independent story segments

### Best Practices for Start Node
- **Per Graph**: Each dialogue graph should have its own Start Node
- **Logical Beginning**: Connect it to the actual beginning of that segment
- **Setup Elements**: Use it to initialize any needed systems for that segment
- **Testing**: Always test that the segment begins correctly from this point

## Exit Node: The End of Your Story Segment (Returns to Main Menu)

### What is the Exit Node?
- **Purpose**: Marks the definitive end of a story segment
- **Function**: **Immediately ends the current dialogue and returns the player to the main menu**
- **Special Role**: Provides a clean way to end the story experience and return to the main menu
- **Navigation Control**: Always returns to the main menu, not to other story graphs

### How the Exit Node Works
1. **Placement**: Add at the end of story segments when you want to return to the main menu
2. **Execution**: When reached, it immediately ends the current dialogue
3. **Navigation**: **Always returns players directly to the main menu** (never to other graphs)
4. **Complete Exit**: Provides a definitive end to the current story experience

![](images/Pasted%20image%2020251220170419.png)

### Key Features
- **Definitive Ending**: Marks the complete end of the current story experience
- **Menu Return**: **Always sends players back to the main menu** (not other graphs)
- **Game Flow**: Controls the return to main menu after story completion
- **Finality**: Provides a clear, final ending to story segments

### Best Practices for Exit Node
- **Strategic Placement**: Use at the end of complete story experiences
- **Main Story Endings**: Use for the end of main storylines that should return to menu
- **User Experience**: Provide clear endings that feel complete before menu return
- **Consistent Behavior**: Always returns to the main menu (not other graphs)

## Jump To Dialogue Node (For Graph-to-Graph Transitions)

**Important Note**: If you want to transition from one graph to another (rather than returning to the main menu), use the **JumpToDialogueNode** instead of the Exit Node. The JumpToDialogueNode allows you to:
- End the current graph
- Immediately start a different graph
- Continue the story without returning to the main menu

Use **Exit Node** when you want to end the story and return to the main menu.
Use **Jump To Dialogue Node** when you want to continue the story in a different graph.

## How They Work Together

### Story Segment Flow
```
[Start Node] → [Your Story Content] → [Exit Node (returns to menu)]
```

### Or with Jump To Dialogue Node
```
[Start Node] → [Your Story Content] → [JumpToDialogueNode (goes to another graph)]
```

### Common Patterns
1. **Individual Segments**: Each graph has its own Start Node
2. **Complete Endings**: Use Exit Node for definitive story endings that return to menu
3. **Graph Transitions**: Use JumpToDialogueNode to move between different story graphs
4. **Section Completion**: Start Node begins a section, Exit Node ends it with menu return

## Practical Applications

### Main Story Ending
- One Start Node begins the main story
- Exit Node at the end returns players to the main menu
- Complete story experience with definitive ending

### Independent Mini-Stories
- Start Node begins a self-contained story
- Exit Node ends it and returns to menu
- Players can select other stories from the menu

### Epilogue or Bonus Content
- Start Node begins bonus content
- Exit Node returns to menu after completion
- Optional content that ends definitively

## Tips for Success

### For Start Node
- Make sure each graph has its own clear Start Node
- Test that each segment begins correctly from its Start Node
- Ensure the Start Node connects to the appropriate content for that graph
- Keep it simple but effective for that specific segment

### For Exit Node
- Use only when you want to return to the main menu
- Reserve for definitive story endings
- Consider if JumpToDialogueNode might be more appropriate for graph-to-graph transitions
- Test that it properly returns to the main menu

## Troubleshooting Common Issues

### Start Node Problems
- **Segment doesn't begin**: Check that each graph has a properly designated Start Node
- **Wrong beginning**: Verify the Start Node connects to the right content in that graph
- **Multiple starts per graph**: Each graph should typically have one main Start Node

### Exit Node Problems
- **Story doesn't end**: Verify the Exit Node is properly placed in the graph
- **Expected different destination**: Remember Exit Node always returns to main menu (use JumpToDialogueNode for graph transitions)
- **Unexpected behavior**: Test that Exit Node properly ends the dialogue and returns to menu

The Start and Exit Nodes are fundamental to creating organized, professional visual novel experiences, with the Exit Node specifically providing a way to definitively end story segments and return players to the main menu.