# Replace With Prefab Tool
The "Replace With Prefab" tool is a custom unity editor script that simplifies the process of replacing selected GameObjects in the scene with a specified prefab or other models/GameObjects.

## How to Use:

In the Unity Editor, navigate to the "Tools" menu at the top.
Find and select "Replace With Prefab" from the dropdown.

## Setting the Prefab:

In the tool window that appears, you will find an "Object" to specify the prefab or model.
Click on the field and choose the desired prefab/model from the project assets.

## Replacing Objects:

Select one or more GameObjects in the scene hierarchy or scene view.
Press the "Replace" button in the tool window.

## Result:

The selected GameObjects will be replaced with instances of the chosen prefab or models.
The new GameObjects will inherit the position, rotation, and scale of the original ones.

## Additional Information:
The tool supports both regular GameObjects and prefabs. It should handle prefab instantiation based on the type of the selected prefab.
The script uses Unity's PrefabUtility and Undo system to ensure proper instantiation and undo functionality.
The "Selection count" label in the tool window provides feedback on the number of currently selected GameObjects.

![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/ef65566f-08da-49fd-bbbe-13faa8b071ca)
