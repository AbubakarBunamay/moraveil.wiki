# Flashlight Controller
The Flashlight Controller is a script designed to handle the flashlight feature. Currently the flashlight can illuminate objects and change their colors based on the setup. This script needs to be added on the flashlight component in the game.

![5](https://github.com/AbubakarBunamay/moraveil/assets/18227875/8ee8fca9-2d7b-4cd6-ac3c-be103897c81e)

## Flashlight properties

### Flashlight
This represents the actual light source of the flashlight. 

### Raycast Distance
Determines how far the flashlight's light can reach to detect objects.

### Target Color
Specifies the color that objects will change to when illuminated by the flashlight.

### Color Change Duration
Defines how quickly objects change their color when illuminated by the flashlight.

# Player Compass
This is responsible for ensuring that a compass image accurately reflects the direction in which the player's camera is facing. It achieves this by continuously updating the compass's rotation based on the camera's rotation. To set it up you need to drag and drop this script to the compass image.

![6](https://github.com/AbubakarBunamay/moraveil/assets/18227875/08bcd5b5-8405-4ced-9cd6-772b3030a178)

## Compass properties

### CamTransform
This stores a reference to the camera's transform. It is essential for accessing the camera's rotation and orientation.

# Camera Shake 
This script connects to stress manager and allows customization of the duration and intensity of the camera shake and smoothly recover the camera to its original position. This script is to be attached to a the MainCamera.

![7](https://github.com/AbubakarBunamay/moraveil/assets/18227875/a913b53f-1e59-49c9-af57-d6612dd7656d)

## Camera Shake Properties

### Shake Duration 
This represents the duration of the camera shake effect. This can be set up separately but if connected with stress, then to update on the stress manager.

### Shake Magnitude 
Specifies the magnitude or strength of the camera shake. This can be set up separately but if connected with stress, then to update on the stress manager.

### Recovery Speed
Determines the speed at which the camera smoothly recovers from the shake and returns to its original position.

# Interaction
To be updated

