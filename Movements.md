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
