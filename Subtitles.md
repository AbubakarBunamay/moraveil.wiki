# Overview
The Subtitle Manager in our game is responsible for managing the display of subtitles during gameplay. It handles the synchronization and presentation of dialogue lines.

## Setting Up Subtitles
### Creating Subtitle Text Assets:
* Right-click in the Unity project hierarchy.
* Go to "Create" > "Subtitle Text" to create a new Subtitle Text asset.
* Repeat this step for each set of subtitles to be used. These assets will hold the dialogue and pause data for each subtitle sequence.

![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/ba0efd08-b7d0-49f2-a920-ba583d1d6a78)

### Configuring SubtitleTexts:
* Open the newly created SubtitleTexts asset by double-clicking on it in the Unity Editor.
* Populate the dialogue array with the dialogue lines for the subtitle sequence.
* Populate the pauseUntilNextLine array with the pause durations (in seconds) between each dialogue line.

See example below 

![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/831ccc88-92ac-4aa0-8ecd-58e478951e29)

### Customizing Subtitles:
* You can adjust the size of the dialogue and pauseUntilNextLine arrays to match the number of dialogue lines in the sequence.
* You can customize the appearance of subtitles by adjusting the properties of the TextMeshProUGUI object assigned to the subtitleText field in the player prefab under the HUD. 

**Note**

Ensure that dialogue lines and pause durations are entered accurately to maintain synchronization with the audio/visual elements in your game.
