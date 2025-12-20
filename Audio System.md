## What is the Audio System?
## Key Concepts

### 1. Audio Nodes
- **Think of them as "sound triggers"**: Each time you want to play a sound or music, you use an audio node.
- **What they do**: Play specific audio files, control volume, manage playlists, or adjust audio settings.
- **How they work**: They appear as boxes in your visual script that you connect to control when sounds play.

### 2. Audio Types
- **Sound Effects (SFX)**: Short sounds like footsteps, door creaks, or environmental sounds
- **Music**: Longer pieces that set the mood and atmosphere of scenes

### 3. Audio Controls
- **Volume**: How loud or soft the audio plays
- **Looping**: Whether audio repeats continuously or plays once
- **Fading**: Gradual changes in volume for smooth transitions
- **Playback**: Start, stop, pause, and resume controls

## Core Audio Nodes

### Play Sound Node
- **Purpose**: Plays a specific sound effect once
- **How to use**: 
  Drag the node into your visual script
  Select the audio clip you want to play
  Connect input to resu
- **What happens**: The selected sound plays immediately when this part of the story runs

![](images/Pasted%20image%2020251220162038.png)

### Play Music Node
- **Purpose**: Plays background music for a scene
- **How to use**:
  Add the node to your script at the start of a scene
  Select the music track you want to play
  Often set to loop so it continues playing
- **What happens**: Music starts playing in the background of your scene

![](images/Pasted%20image%2020251220162117.png)

### Stop Sound Node
- **Purpose**: Stops a currently playing sound effect
- **How to use**:
  Place this node where you want to stop audio
  Connect target sound from Create Audio or from Result port from Play Sound Node
- **What happens**: Any currently playing sound effects stop

![](images/Pasted%20image%2020251220163119.png)

### Stop Music Node
- **Purpose**: Stops currently playing background music
- **How to use**:
  Add when you want music to end
  Connect to transition points in your story
- **What happens**: Background music stops playing

![](images/Pasted%20image%2020251220162158.png)
### Set Playlist Music Node
- **Purpose**: Creates a playlist of music that plays in sequence
- **How to use**:
  Add multiple audio clips to the playlist
  Music will play through the list automatically
- **What happens**: Music plays from the playlist, moving to the next track when one ends

![](images/Pasted%20image%2020251220162229.png)
### Clear Playlist Music Node
- **Purpose**: Empties the current music playlist
- **How to use**:
  Add when you want to clear the music queue
  Useful before setting up new playlists
- **What happens**: Removes all music from the current playlist

![](images/Pasted%20image%2020251220162258.png)
## Audio Effects and Controls
- **Fade In/Out**: Gradually increase or decrease volume
- **Balance**: Control left/right speaker balance
- **3D Settings**: Make sounds seem to come from specific directions

### Music Management
- **Looping**: Keep music playing continuously
- **Crossfading**: Smoothly transition between tracks
- **Playlist Management**: Queue multiple songs to play in order
- **Music States**: Pause, resume, or restart music as needed

### Sound Effects
- **One-shot Sounds**: Play sounds that don't loop
- **Scheduled Playback**: Play sounds at specific times
- **Delayed Playback**: Play sounds after a delay
- **Spatial Audio**: Make sounds feel like they come from specific locations

## How the Audio System Works

### The Basic Flow
1. **You select audio**: Using audio nodes, you choose what to play
2. **The system manages it**: Audio plays through the engine's audio system
3. **You control timing**: Audio plays when specific parts of your story run
4. **Effects are applied**: Volume, fading, and other effects are handled automatically
5. **Player hears the audio**: Sound enhances the story experience

### Integration with Other Systems
- **Works with dialogue**: Audio sets the mood for conversations
- **Connects to background system**: Audio complements visual scenes
- **Supports save/load**: Audio states are preserved when players save
- **Character system integration**: Audio can be tied to character actions

## Using the Audio System

### Adding Your First Sound Effect
1. **Prepare an audio file**: Have your sound effect ready (WAV, MP3, or OGG format)
2. **Add a PlaySoundNode**: Drag it into your visual script

![](images/Pasted%20image%2020251220162400.png)
 
 **Assign your audio**: Click on the node and select your sound file

![](images/Pasted%20image%2020251220162422.png)

**Connect to story flow**: Link it to where the sound should occur

![](images/Pasted%20image%2020251220162509.png)

**Test your scene**: Run the game to hear your sound effect

### Setting Up Background Music
**Choose your music track**: Select an appropriate background track

![](images/Pasted%20image%2020251220162702.png)

**Add a Play Music Node**: Place it at the beginning of your scene

![](images/Pasted%20image%2020251220162730.png)

**Enable looping**: Check the loop option if you want continuous play
**Connect to story flow**: Link it to start your scene
**Add a stop node**: Use StopMusicNode when the scene ends

### Managing Audio Transitions
- **Fade between tracks**: Use fade nodes for smooth music transitions
- **Volume changes**: Adjust volume to match story intensity
- **Silent moments**: Use stop nodes for dramatic pauses
- **Layered audio**: Combine multiple audio elements for complex scenes

## Special Features

### Audio Mixing
- **Separate channels**: Music and sound effects on different channels
- **Volume balancing**: Adjust relative volumes of different audio types
- **Independent controls**: Control music and SFX separately

### Performance Optimization
- **Efficient playback**: System optimized for smooth audio performance
- **Memory management**: Handles audio loading/unloading automatically
- **Quality scaling**: Adjusts to different device capabilities

### Save System Integration
- **State preservation**: Audio states are remembered when players save
- **Consistent experience**: Players return to the same audio state
- **Progress tracking**: Audio states are part of game progress

## Best Practices for Audio Design

### 1. Audio Quality
- Use high-quality audio files for professional results
- Ensure consistent volume levels across all audio
- Test audio on different devices and headphones

### 2. Story Enhancement
- Choose music that supports your narrative
- Use sound effects to enhance immersion
- Consider the emotional impact of your audio choices

### 3. Technical Considerations
- Use appropriate file formats and sizes
- Optimize audio for your target platform
- Consider file size limitations for distribution

### 4. Player Experience
- Provide volume controls for different preferences
- Use audio to guide player attention
- Balance audio so it enhances rather than distracts

## Common Scenarios

### Basic Music Setup
- Background music that plays during dialogue
- Simple PlayMusicNode followed by dialogue
- Professional-sounding audio accompaniment

### Scene Transitions
- Changing music to match different locations
- Using fade effects for smooth transitions
- Maintaining narrative flow with audio

### Sound Effects Integration
- Environmental sounds that enhance scenes
- Character action sounds for immersion
- Interface sounds for player feedback

### Dramatic Audio Moments
- Music swells for emotional scenes
- Sound effects for dramatic impact
- Audio silence for tension or focus

The Audio System is designed to be intuitive for storytellers rather than requiring technical knowledge, focusing on the creative aspects of audio storytelling while handling all the technical implementation automatically.