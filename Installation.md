GridWave ships as a Hytale plugin JAR. There are two steps: the core plugin and the optional node editor workspace.

1. Core plugin
1
Download the release
Grab the latest JAR from the Releases page ↗.

2
Place in your Mods folder
Drop the JAR into either your global or world-specific Mods folder.

2. Node editor support (optional)
Node modding is not yet officially supported by Hytale — this requires replacing files manually.

1
Copy the workspace files
Copy the contents of HytaleGenerator Java from the src/main/resources/Client/NodeEditor/Workspaces/ directory in this repo into:

%Appdata%\Hytale\install\release\package\game\latest\Client\NodeEditor\Workspaces\HytaleGenerator Java
The included workspace file is a full replacement for the original. If you have other node mods installed, manually merge the differences rather than doing a wholesale replace.

Installing GridWaveExamples
Put the GridWaveExamples JAR into your mod folder. Follow the same node editor setup above if you want to use the example graphs in the editor. See the GridWaveExamples repo ↗ for the latest examples.