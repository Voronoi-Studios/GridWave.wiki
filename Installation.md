# Installation

GridWave ships as a Hytale plugin JAR. Setup has two parts: the core plugin and the optional Node Editor workspace.

---

## 1. Core plugin

1. Download the latest JAR from the [Releases page](https://github.com/Voronoi-Studios/GridWave/releases).
2. Place the JAR in your **global** or **world-specific** `Mods` folder.

---

## 2. Node Editor support (optional)

> **Note:** Node modding is not yet officially supported by Hytale. This requires manually replacing files.

1. Copy the contents of [`[HytaleGenerator Java](https://github.com/Voronoi-Studios/GridWave/tree/main/src/main/resources/Client/NodeEditor/Workspaces/HytaleGenerator%20Java)`](https://github.com/Voronoi-Studios/GridWave/tree/main/src/main/resources/Client/NodeEditor/Workspaces/HytaleGenerator%20Java) from this repo into the corresponding folder on your machine:

```
%Appdata%\Hytale\install\release\package\game\latest\Client\NodeEditor\Workspaces\HytaleGenerator Java
```

> **Caution:** The included `_Workspace` file is a full replacement for the original. If you have other node mods installed, manually merge the differing sections rather than doing a wholesale replace.

---

## 3. [GridWaveExamples](https://github.com/Voronoi-Studios/GridWaveExamples) (optional)

1. Place the [GridWaveExamples](https://github.com/Voronoi-Studios/GridWaveExamples) JAR in your `Mods` folder.
2. Follow the same Node Editor setup above to use the example graphs in the editor.

---

*Next: [How It Works](How-It-Works)*