The game uses a character controller component to control the player\

![1](https://github.com/AbubakarBunamay/moraveil/assets/18227875/fd0ab73c-7399-4d2b-a069-66972bad4247)

# Character Controller Properties

## Slope Limit
Slope Limit: The "Slope Limit" property of the Character Controller is a crucial setting for controlling how steep of an incline the character can walk or move on. It defines the maximum slope angle (in degrees) that the character can traverse without losing footing or sliding. Setting a higher slope limit allows the character to navigate steeper terrain.

## Step Offset
Step Offset: The "Step Offset" property determines the maximum height of steps or obstacles the character can automatically climb. It's a useful property for ensuring that the character smoothly traverses small height variations in the terrain without getting stuck.

## Skin Width
Skin Width: The "Skin Width" property defines the thickness of the collision detection skin around the character. A larger skin width can help prevent unwanted collisions and improve the character's interaction with the environment, especially when the character is moving near obstacles.

## Min Move Distance
Min Move Distance: This property sets a minimum distance that the character must move before Unity will detect and resolve collisions. It can help prevent tiny, unwanted collisions that might occur due to small numerical inaccuracies in the physics calculations.

## Center
Center: The "Center" property determines the position of the character's center in its local space. Adjusting this can affect the character's balance and how it interacts with the environment.

## Radius
Radius: The "Radius" property specifies the radius of the character's collision capsule. It affects the character's ability to squeeze through narrow passages and how it interacts with other colliders in the scene.

## Height
Height: The "Height" property sets the height of the character's collision capsule. Adjusting this property can affect the character's overall size and collision behavior.

FPS Controller Properties
## Character Height

Original Center: This property holds the original center of the character. You can adjust this value to modify the character's center position, affecting collision behavior and interactions.

Original Height: Defines the original height of the character. You can use this property to control the character's size and interactions with the environment.

## # Movement

Movement Speed: Specifies the default movement speed of the character when not running. This value determines how fast the character moves in the game world and can be adjusted to change the character's base movement speed.

Running Speed: Sets the speed of the character when running. You can modify this property to control the character's running speed.

Gravity: Represents the gravitational force applied to the character, affecting how the character falls in the game world. You can change this property to adjust how fast the character falls.

## Swimming

Swim Speed: Determines the character's speed while swimming. This property can be customized in the Unity Inspector to control the character's swim speed.

Swim Rotation Speed: Controls the rotation speed of the character when swimming, and you can adjust this property in the Inspector.

Water Gravity: Defines the gravity when the character is underwater. You can use this property to make the character feel buoyant or simulate underwater physics.

Is Underwater: A toggle property in the Inspector, indicating whether the character is currently underwater. You can set this property to 'true' or 'false' as needed.

Cam Amplitude: This property can be adjusted in the Inspector to control camera movement amplitude while swimming.

Cam Frequency: Another property to adjust camera movement frequency while swimming, which can be customized in the Unity Inspector.

Swimming Stress Delay: Specifies the delay before the character starts experiencing stress while underwater. You can modify this property in the Unity Inspector.

## Jumping

Jump Height: A serialized field in the Inspector that determines the character's jump height. You can customize this property to control the character's jumping ability.

Max Jumps: Defines the maximum number of jumps allowed. This property can be modified in the Unity Inspector to set the maximum jump count.\

![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/fda1ff66-38ea-4a93-ba9f-785f9ea06cc9)

