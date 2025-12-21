## Show Variants Node
The Show Variants Node allows you to present multiple choice options to the player, enabling branching storylines based on player selections

![](images/Pasted%20image%2020251221160453.png)

## Purpose
- Present multiple choice options to the player
- Enable player-driven story branching
- Capture player selection for further logic
- Control UI elements during selection

## Inputs and Outputs
- **Variants Input**: Array of string options to present to the player
- **Hide Characters Input**: Whether to hide character sprites during selection
- **Hide Dialog Window Input**: Whether to hide the dialogue window during selection
- **Return Character Visible Input**: Whether to restore character visibility after selection
- **Animation Type**: Style of animation for the choice buttons
- **Selected Index Output**: Returns the index (starting from 0) of the player's selection

## Features
- **Dynamic Options**: Can accept variable number of choice options
- **UI Control**: Options to hide/show characters and dialog during selection
- **Animation Support**: Different button animation styles
- **Localization**: Supports localized text through ILocalizationNode interface
- **Save System Integration**: Can save selection state through ISaveProgressNode interface

## Usage
1. Define the text options for each variant/choice
2. Connect the node to your dialogue flow
3. The node will display the options to the player
4. Capture the selected index output for conditional logic
5. Use the index to determine which story path to follow (With compare integers Node)

![](images/Pasted%20image%2020251221155443.png)

![](images/Pasted%20image%2020251221155526.png)
## Example Use Cases
- Player choice consequences
- Dialogue branching options
- Inventory selection menus
- Character interaction choices
- Story path selection
- Good works with [[If Node]] and [[Compare Integers]]