# Stress Manager

![4](https://github.com/AbubakarBunamay/moraveil/assets/18227875/ffba2aa6-5bcd-4430-8768-a15f382e90e6)

## Stress Manager Properties

### Max Stress
Defines the maximum stress level that the player can reach. This property sets the upper limit for the player's stress level.

### Stress Increase Rate
Determines the rate at which stress increases per second. This property controls how quickly the player's stress level rises during stressful events in the game.

### Stress Decrease Rate
Specifies the rate at which stress decreases per second. This property governs how fast the player's stress level decreases, potentially through relaxation or other means.

### Player Tag
Represents the tag assigned to the player GameObject, allowing the script to identify the player within the game world.

### Stress Meter Bar
Refers to the UI element that displays the player's current stress level in the game's user interface.

### Dark Screen
This element is used to create a full-screen darkening effect, providing visual feedback related to the player's stress level.

### Stress Canvas Group
Controls the visibility or transparency of UI elements associated with stress management.

### Current Stress 
Stores the player's current stress level, changing dynamically as the player's stress increases or decreases during gameplay.

### Camera Shake Manager
This property references the CameraShakeManager component, enabling camera shake effects related to stress management.

### Max Shake Magnitude
Specifies the maximum magnitude of camera shake, controlling the intensity of camera shake when triggered by the stress manager.

### Max Shake Duration
Determines the maximum duration of camera shake when triggered by the stress manager.

**NOTE:**
1. Set up by dragging the HUD elements triggering stress on inspector if not effect is visible 

# Moraveil Scene Manager


## SceneManager Properties

### pausemenuUI
Reference to the pause menu UI GameObject.

### restartmenuUI
Reference to the restart menu UI GameObject.

### settingsmenuUI
Reference to the settings menu UI GameObject.

### startmenuUI
Reference to the start menu UI GameObject.

### masterVolumeSlider
Reference to the master volume slider 

### musicVolumeSlider
Reference to the music volume slider

### sfxVolumeSlider
Reference to the sfx volume slider

### dialogueVolumeSlider
Reference to the dialogue volume slider

# Sound Manager

## Sound Manager Property

### audioMixer
Reference to the master audio mixer

# Lily Sound Manager


## Lily Sound Manager Properties

### lilySounds
Reference to the all various lily sounds

# Interaction Manager
This manager has no properties to be referenced to but controls and sets up player to perform interactions overall. 
