## What is the Jump To Dialogue Node?

The Jump To Dialogue Node is a special node in SNEngine that allows you to transition from one story graph to another while ending the current one. Think of it as a "bridge" between different parts of your story - it works like an Exit Node but instead of returning to the main menu, it seamlessly transfers players to a different story graph.

## How Jump To Dialogue Node Differs from Exit Node

### Exit Node Behavior
- **Ends current story segment** and returns to the main menu
- **Completes the current graph** and exits the dialogue system
- **Player returns to menu** to make new selections

### Jump To Dialogue Node Behavior
- **Ends current story segment** but continues the game in a new graph
- **Completes the current graph** and immediately starts a different one
- **Player continues playing** in a new story section without returning to menu

## Key Features

### Transition Control
- **Graph Selection**: Choose which specific graph to jump to
- **Seamless Flow**: Maintains the story flow without menu interruption
- **Complete Current Graph**: Properly ends the current story before jumping
- **New Graph Start**: Immediately begins the selected destination graph

### Visual Properties
- **Width**: 260 pixels wide for better visibility and configuration
- **Color**: Gray tint (#3b3b3b) to distinguish it from other nodes
- **Appearance**: Clearly marked to indicate its special function

## How to Use Jump To Dialogue Node

### Setting Up the Jump
1. **Add the Node**: Drag JumpToDialogueNode into your story sequence
2. **Select Destination**: Choose the dialogue graph you want to jump to
3. **Connect Properly**: Place it at the end of the section where the jump should occur
4. **Test the Transition**: Verify the jump works as expected

![](images/Pasted%20image%2020251220170557.png)

![](images/Pasted%20image%2020251220170634.png)

![](images/Pasted%20image%2020251220170659.png)

![](images/Pasted%20image%2020251220170735.png)
### Best Practices for Jumping
- **Logical Transitions**: Jump at natural story breaks or chapter endings
- **Clear Destination**: Ensure the destination graph makes sense for the story flow
- **Consistent Experience**: Make sure both graphs feel part of the same story
- **Testing**: Always test jumps to ensure smooth transitions

## Practical Applications

### Chapter-Based Structure
- **Chapter End**: Use Jump To Dialogue Node at the end of each chapter
- **Next Chapter**: Jump to the next chapter's graph seamlessly
- **Continuous Reading**: Players continue without menu interruptions

### Branching Stories
- **Path Selection**: Jump to different graphs based on player choices
- **Story Divergence**: Create different story paths that branch off
- **Multiple Endings**: Lead to different ending graphs based on choices

### Modular Story Design
- **Independent Sections**: Keep story sections in separate graphs
- **Easy Navigation**: Jump between different story modules
- **Flexible Structure**: Reorganize story flow by changing jump destinations

### Special Events
- **Side Stories**: Jump to special event or bonus story graphs
- **Character Focus**: Transition to character-specific story graphs
- **World Exploration**: Move between different location-based graphs

## Integration with Other Nodes

### Inheritance from ExitNode
- **Shared Functionality**: Inherits proper graph ending behavior
- **Consistent Handling**: Uses the same exit procedures as Exit Node
- **Service Integration**: Works with the DialogueService for proper transitions

### Relationship to Start Node
- **Destination Start**: The jump will begin at the Start Node of the destination graph
- **Graph Continuity**: Maintains proper story flow between graphs
- **Initialization**: New graph initializes properly after the jump

## Tips for Success

### For Jump Transitions
- **Clear Story Logic**: Ensure the jump makes sense in your narrative
- **Consistent Style**: Keep story tone consistent between graphs
- **Test All Paths**: Verify all jump destinations work correctly
- **Save Compatibility**: Ensure jumps work properly with save/load systems

### Avoiding Common Issues
- **Circular Jumps**: Avoid jumps that create infinite loops between graphs
- **Missing Graphs**: Verify destination graphs exist and are properly configured
- **Story Discontinuity**: Ensure story flow makes sense across jumps
- **Character State**: Consider character positions and states when jumping

## When to Use Jump To Dialogue Node vs Exit Node

### Use Jump To Dialogue Node When:
- Transitioning between story chapters
- Moving to continuation graphs
- Creating branching story paths
- Want to maintain continuous gameplay
- Jumping to related story content

### Use Exit Node When:
- Ending the story completely
- Returning players to the main menu
- Completing independent mini-stories
- Wanting to interrupt gameplay for menu choices

The Jump To Dialogue Node provides a powerful way to create complex, interconnected story experiences while maintaining smooth, professional transitions between different story graphs.