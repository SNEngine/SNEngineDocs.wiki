This guide will walk you through setting up a new project with SNEngine from scratch.

## Prerequisites

- Unity Hub
- Unity 6 (recommended version)

## Step-by-Step Instructions

### 1. Create Empty URP 2D Project

1. Open Unity Hub
2. Click "New Project"
3. Select the "2D Renderer" template (URP - Universal Render Pipeline)
4. Name your project
5. Click "Create Project"

![](images/Pasted%20image%2020251221192210.png)

### 2. Configure Project Settings

Before installing SNEngine, you need to add a define symbol to enable UniTask support:

**Option 1: Manual Setup**
1. Go to `Edit > Project Settings`
2. Navigate to the `Player` tab
3. Expand `Other Settings`
4. Find the `Scripting Define Symbols` field
5. Add `UNITASK_DOTWEEN_SUPPORT` to the list
6. Close the Project Settings window

**Option 2: Using SNEngine_Symbols.exe Utility (Recommended)**
1. Download the utility from https://github.com/SNEngine/SNEngineUtils/releases/
2. Simply run (double-click) the `SNEngine_Symbols.exe` file - it will automatically configure the required symbols in your Unity project
3. The utility will prompt you to select your Unity project folder - navigate to and select your project's root folder
4. The utility will add `UNITASK_DOTWEEN_SUPPORT` to the Scripting Define Symbols field

![](images/Pasted%20image%2020251226111014.png)

![](images/Pasted%20image%2020251226111054.png)

![](images/Pasted%20image%2020251221192518.png)

![](images/Pasted%20image%2020251221192555.png)
### 3. Install SNEngine

1. Download the SNEngine unitypackage file
2. In Unity, go to `Assets > Import Package > Custom Package...`
3. Select the downloaded SNEngine unitypackage file
4. Click "Import" and wait for the import to complete

![](images/Pasted%20image%2020251221192653.png)

![](images/Pasted%20image%2020251221192721.png)

![](images/Pasted%20image%2020251221192811.png)
### 4. Run SNEngine Setup

After importing SNEngine, you need to run the setup:

1. In the Unity top menu, navigate to `SNEngine > Setup` (or `SNEngine > Welcome`)
2. Click the "Setup" button in the window that appears
3. Wait for the setup process to complete

![](images/Pasted%20image%2020251221193053.png)

![](images/Pasted%20image%2020251221193136.png)

![](images/Pasted%20image%2020251221193207.png)
### 5. Setup Complete!

Your project is now ready to use SNEngine. You can start creating your visual novel game using the SNEngine framework.

## Next Steps

- Check out the [[Getting Started Dialogue]] guide
- Learn about the [[Node System]]
- Explore the [[Character System]]