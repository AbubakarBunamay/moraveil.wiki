The game uses a character controller component to control the player\

![1](https://github.com/AbubakarBunamay/moraveil/assets/18227875/fd0ab73c-7399-4d2b-a069-66972bad4247)

# Character Controller Properties

## Slope Limit
The "Slope Limit" property of the Character Controller is a crucial setting for controlling how steep of an incline the character can walk or move on. It defines the maximum slope angle (in degrees) that the character can traverse without losing footing or sliding. Setting a higher slope limit allows the character to navigate steeper terrain.

## Step Offset
The "Step Offset" property determines the maximum height of steps or obstacles the character can automatically climb. It's a useful property for ensuring that the character smoothly traverses small height variations in the terrain without getting stuck.

## Skin Width
The "Skin Width" property defines the thickness of the collision detection skin around the character. A larger skin width can help prevent unwanted collisions and improve the character's interaction with the environment, especially when the character is moving near obstacles.

## Min Move Distance
This property sets a minimum distance that the character must move before Unity will detect and resolve collisions. It can help prevent tiny, unwanted collisions that might occur due to small numerical inaccuracies in the physics calculations.

## Center
The "Center" property determines the position of the character's center in its local space. Adjusting this can affect the character's balance and how it interacts with the environment.

## Radius
The "Radius" property specifies the radius of the character's collision capsule. It affects the character's ability to squeeze through narrow passages and how it interacts with other colliders in the scene.

## Height
The "Height" property sets the height of the character's collision capsule. Adjusting this property can affect the character's overall size and collision behavior.

# FPS Controller Properties

## Character Height

_Original Center_: This property holds the original center of the character. You can adjust this value to modify the character's center position, affecting collision behavior and interactions.

_Original Height_: Defines the original height of the character. You can use this property to control the character's size and interactions with the environment.

## Movement

_Movement Speed_: Specifies the default movement speed of the character when not running. This value determines how fast the character moves in the game world and can be adjusted to change the character's base movement speed.

_Running Speed_: Sets the speed of the character when running. You can modify this property to control the character's running speed.

_Gravity_: Represents the gravitational force applied to the character, affecting how the character falls in the game world. You can change this property to adjust how fast the character falls.

## Swimming

_Swim Speed_: Determines the character's speed while swimming. This property can be customized in the Unity Inspector to control the character's swim speed.

_Swim Rotation Speed_: Controls the rotation speed of the character when swimming, and you can adjust this property in the Inspector.

_Water Gravity_: Defines the gravity when the character is underwater. You can use this property to make the character feel buoyant or simulate underwater physics.

_Is Underwater_: A toggle property in the Inspector, indicating whether the character is currently underwater. You can set this property to 'true' or 'false' as needed.

_Cam Amplitude_: This property can be adjusted in the Inspector to control camera movement amplitude while swimming.

_Cam Frequency_: Another property to adjust camera movement frequency while swimming, which can be customized in the Unity Inspector.

_Swimming Stress Delay_: Specifies the delay before the character starts experiencing stress while underwater. You can modify this property in the Unity Inspector.

## Jumping

_Jump Height_: A serialized field in the Inspector that determines the character's jump height. You can customize this property to control the character's jumping ability.

_Max Jumps_: Defines the maximum number of jumps allowed. This property can be modified in the Unity Inspector to set the maximum jump count.\

![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/fda1ff66-38ea-4a93-ba9f-785f9ea06cc9)

# Mouse Handler Properties
This script is responsible for handling mouse input to control the rotation of the camera or view in your FPS controller. It allows the player to look around in the game world.

## Mouse handler properties 

_Horizontal Speed_: This property represents the horizontal rotation speed when moving the mouse. It determines how fast the camera or view rotates horizontally in response to mouse movement.

_Vertical Speed_: This property sets the vertical rotation speed when moving the mouse. It controls the speed at which the camera or view rotates vertically in response to mouse input.

![3](https://github.com/AbubakarBunamay/moraveil/assets/18227875/b140625e-5ca4-4ee7-84d9-14921576bcae)


