## Working With Sprite Objects Using Nodes
You can control Sprite Objects using visual nodes in your game's flow charts. These nodes let you manipulate 2D images without writing code.

## Getting a Sprite Object
- **Get Sprite Object Node**: Gets a ready-to-use Sprite Object from the service
- Use this as the starting point for any Sprite Object manipulation

## Showing and Hiding
- **Show Sprite Object Node**: Makes a Sprite Object visible and can set its image
- **Hide Sprite Object Node**: Makes a Sprite Object invisible

## Animation Nodes
- **Fade Nodes**: Make Sprite Objects fade in or out, or change transparency
- **Move Node**: Move a Sprite Object to a new position smoothly
- **Set Color Node**: Change the color of a Sprite Object with a smooth transition

## How to Connect Nodes
1. Start with Get Sprite Object Node
2. Connect it to Show Sprite Object Node to display an image
3. Add animation nodes to make it move, fade, or change
4. Optionally use Hide Sprite Object Node to make it disappear

## Input Connections
Nodes can accept values in two ways:
- **Connected**: Values come from other nodes in your chart
- **Default**: If nothing is connected, it uses the value set in the node properties

This gives you flexibility to either use fixed values or dynamic values from your game.