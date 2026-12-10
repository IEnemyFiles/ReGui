# Prefabs

ReGui builds its UI from a Roblox model (the "prefabs"), published as asset 71968920594655.
The model is NOT stored in this repository.

To keep your own copy:
1. Roblox Studio command bar:
   game:GetService("InsertService"):LoadAsset(71968920594655).Parent = workspace
2. Right-click the inserted model > "Save to File..." > save as `ReGui-Prefabs.rbxm`
3. Put the file in this folder (`assets/ReGui-Prefabs.rbxm`). The release workflow attaches it to every release.

Using it:
- Executor: copy `ReGui-Prefabs.rbxm` into your executor's workspace folder. ReGui loads it
  automatically when the asset id cannot be loaded.
- Roblox: upload the model, make it public, and set `ReGui.PrefabsId` to the new id.
