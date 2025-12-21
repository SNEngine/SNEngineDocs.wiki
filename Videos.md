## Overview
The SNEngine Video Player System provides functionality to play, control, and manage video content in your visual novel. It includes node-based controls for integrating video playback into your story flow.

## Key Components

### Novel Video Player
The core video player component that handles video playback with the following features:
- Video rendering via RawImage and RenderTexture
- Audio synchronization through AudioSource
- Aspect ratio management
- WebGL compatibility
- Loading indicators

### Video Service
The system uses a Video Service to manage the video player instance across the game.

## Video Node Types

### Get Video Player Node
- **Purpose**: Retrieves the active video player instance from the VideoService
- **Output**: Returns a NovelVideoPlayer object
- **Usage**: Use this node to get a reference to the video player for other video operations

### Play Video Node
- **Purpose**: Plays a video file with synchronous execution
- **Input**: Video path (must be in StreamingAssets folder)
- **Usage**: Plays the video and continues to the next node immediately

### Play Video Async Node
- **Purpose**: Plays a video file with asynchronous execution
- **Input**: Video path (must be in StreamingAssets folder)
- **Usage**: Waits for the video to finish playing before continuing to the next node

### Show Video Node
- **Purpose**: Makes the video player visible
- **Usage**: Shows the video player on screen

### Hide Video Node
- **Purpose**: Hides the video player
- **Usage**: Makes the video player invisible

### Stop Video Node
- **Purpose**: Stops video playback
- **Usage**: Stops the currently playing video

### Set Loop Video Node
- **Purpose**: Sets whether the video should loop
- **Input**: Boolean value (true for looping, false for single play)
- **Usage**: Controls video looping behavior

### Set Playback Speed Video Node
- **Purpose**: Sets the playback speed of the video
- **Input**: Float value (range 0-10, default 1 for normal speed)
- **Usage**: Changes the speed at which the video plays

### Set Update Mode Video Node
- **Purpose**: Sets how the video time updates
- **Input**: VideoTimeUpdateMode (UnscaledGameTime, GameTime, or RealTime)
- **Usage**: Controls the timing behavior of the video player

## Important File Location Requirements

### StreamingAssets Folder Requirement
**Critical**: All video files must be stored in the `StreamingAssets` folder for proper functionality across all platforms, especially for WebGL builds.

**Why StreamingAssets?**
- Unity's WebGL platform has specific file access limitations
- Video files in StreamingAssets are properly bundled and accessible in WebGL builds
- Other asset folders may not be accessible when deployed to web browsers

**Path Structure:**
```
YourProject/
├── Assets/
│   └── StreamingAssets/
│       └── Videos/
│           ├── intro.mp4
│           ├── scene1.webm
│           └── ending.mp4
```

## Supported Video Formats and Codecs

### Desktop Platforms (Windows, macOS, Linux)
- **MP4**: H.264 codec with AAC audio (recommended)
- **MOV**: H.264 codec with AAC audio
- **AVI**: Various codecs (performance may vary)
- **WMV**: Windows Media Video
- **MPEG**: MPEG-1, MPEG-2, MPEG-4

### WebGL Platform
- **MP4**: H.264 codec with AAC audio (recommended)
- **WEBM**: VP8/VP9 codec with Vorbis/Opus audio (alternative)
- **OGV**: Theora codec with Vorbis audio (alternative)

### Mobile Platforms (iOS, Android)
- **MP4**: H.264 codec with AAC audio (recommended)
- **MOV**: H.264 codec with AAC audio
- **3GP**: H.264 codec with AMR-NB or AAC audio (Android)

### Recommended Video Specifications
- **Resolution**: Up to 1920x1080 (Full HD) for optimal performance
- **Frame Rate**: 24, 30, or 60 FPS (30 FPS recommended)
- **Bitrate**: 5-10 Mbps for 1080p video (adjust based on quality needs)
- **Audio**: AAC, 48 kHz, 128-320 kbps (stereo recommended)

### Codecs for Best Compatibility
1. **Video Codec**: H.264 (AVC) - Best cross-platform support
2. **Audio Codec**: AAC - Best compatibility across all platforms
3. **Container**: MP4 - Universal support and good compression

## Video Integration Workflow

1. **Prepare Video Files**: Encode your videos using recommended formats and codecs
2. **Place in StreamingAssets**: Put all video files in the StreamingAssets folder
3. **Create Video Nodes**: Use PlayVideoNode or PlayVideoAsyncNode to play videos
4. **Control Playback**: Use Show/Hide/Stop nodes to control video display
5. **Configure Settings**: Use SetLoop and SetPlaybackSpeed nodes to customize playback

## Best Practices

### Performance Optimization
- Keep video files compressed but maintain quality
- Use lower resolutions for mobile platforms
- Preload videos when possible
- Use shorter videos for interactive sequences

### WebGL Considerations
- Always place videos in StreamingAssets folder
- Test on target browsers before deployment
- Consider using lower bitrate videos for faster loading
- MP4 format generally works best for WebGL

### Cross-Platform Compatibility
- Test video playback on all target platforms
- Use H.264/AAC in MP4 container for maximum compatibility
- Keep video files appropriately sized for mobile devices
- Consider providing alternative video formats if needed

## Example Use Case

![](images/Pasted%20image%2020251221102949.png)

## Troubleshooting

### Video Not Playing on WebGL
- **Check**: Ensure video is in StreamingAssets folder
- **Check**: Verify video format is supported (MP4 with H.264/AAC recommended)
- **Check**: Confirm video path is correctly specified in the node

### Audio Issues
- **Check**: Audio codec compatibility (AAC recommended)
- **Check**: Audio sample rate (48 kHz recommended)
- **Check**: Audio channel configuration (stereo recommended)

### Performance Issues
- **Check**: Video resolution and bitrate
- **Check**: Simultaneous video and audio processing
- **Check**: Target device capabilities