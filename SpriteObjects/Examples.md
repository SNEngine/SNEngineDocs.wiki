## Common Sprite Object Examples
Here are some practical examples of how to use Sprite Objects in your game.

## Showing an Image
1. Use Get Sprite Object Node to get a Sprite Object
2. Connect it to Show Sprite Object Node and set your image
3. The image appears on screen

## Image Appears Effect
1. Get a Sprite Object
2. Show it with your image
3. Use Fade Node to make it fade in smoothly over 1-2 seconds

## Moving an Image
1. Get and show a Sprite Object with your image
2. Use Move Node to slide the image to a new position
3. Set the duration (e.g., 2 seconds) for how long the movement takes

## Image Disappears Effect
1. Start with your visible image
2. Use Fade Node to fade out over 1-2 seconds
3. Connect to Hide Node to make it disappear completely

## Color Change Effect
1. Get and show a Sprite Object
2. Use Set Color Node to change its color gradually
3. Set the duration for how long the color change takes

## Simple Animation Loop
1. Get and show a Sprite Object
2. Use Scale Node to make it grow and shrink repeatedly
3. This creates a pulsing or breathing effect

## Combining Effects
You can connect multiple animation nodes in sequence:
- Show image → Move to position → Change color → Fade partially → Wait → Fade out → Hide

## Visual Effects
1. Show a Sprite Object with an effect image (like a particle or glow)
2. Use multiple animation nodes to create complex effects
3. For example: Scale, rotate, and fade simultaneously for explosion effects