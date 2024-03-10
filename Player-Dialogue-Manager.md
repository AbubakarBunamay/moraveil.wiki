# Player Dialogue Manager 
The PlayerDialogManager script is responsible for managing and playing various dialogues triggered by events in the game

## References to Update
* voiceAudioSource: AudioSource component responsible for playing the dialogue audio clips. It is updated automatically. 
* stunVoiceLines: Array of AudioClip containing voice lines played when the player is stunned.
* lilypadVoiceLine: AudioClip for the dialogue played when the player steps on a lilypad.
* firstWaterVoiceLine: AudioClip for the dialogue played when the player enters water for the first time.
* mapInteractionDialogue: AudioClip for the dialogue played when the player interacts with the map.

## Usage:
Assign AudioClips assets to the inspector.

![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/acda141c-f902-4688-9151-474f7052d48b)