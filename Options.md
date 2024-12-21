The main screen of **NSOVVG** has several options that respond immediately to keyboard input thanks to the [`CHOISE`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/choice) command.

![NSOVVG](https://github.com/user-attachments/assets/69d700ba-6e0c-4a69-82fb-b53c18def8b7)

"**Current Settings**" displays the global settings currently set for this project.

# [O] - Open config file
You can load **NSOVVG** project files written as **`*.ini`**, which contains the settings the user has set and the channels.

The file format is as follows: (File paths are not enclosed in quotes.)

```
[globalConfig]
xres=        - X resouliton of the video
yres=        - Y resoultion of the video
fps=         - FPS of the video
masteraudio= - Path of the master audio
linemode=    - 'mode' value of FFmpeg 'showwaves' filter
dffont=      - Fonts for channel labels, the font name that is retrieved from the system, not the exact path to the font.
sizefont=    - Size of fonts for channel labels
colorfont=   - Color of fonts for channel labels
bgimage=     - If there is no color (black), 'None', if there is a color, HEX color tabke starting with #, if it is an image or video, the exact path.
darkerbg=    - When importing background media, determine whether to darken it for waveform readability. If so, 'on', otherwise 'off'
[channelConfig]

channel1=    - The exact path of waveform 1
label1=      - Label text for waveform 1
amp1=        - Amplification for waveform 1
color1=      - HEX color table for label text of waveform 1
channel2=    - The exact path of waveform 2
label2=      - Label text for waveform 2
amp2=        - Amplification for waveform 2
color2=      - HEX color table for label text of waveform 2
channel3=    - The exact path of waveform 3
...The same configuration is repeated for more channels...
```

# [S] - Save config file
You can save the current **NSOVVG** project as **`*.ini`**, which contains the settings the user has set and the channels.

For file format, see [`[O] - Open config file`](https://github.com/HeeminTV/NSOVVG/wiki/Options#o---open-config-file) above.

# [M] - Choose master audio
Loads the master audio to be used in the video, and if nothing is loaded until the `[R] - Render!` option is selected, it will be mixed automatically. `*.wav;*.mp3` files are supported.

# [C] - Choose the audio channels
Loads audio files for the waveform to appear in the video. Multiple selection is possible and `*.wav;*.mp3` files are supported.

# [D] - Change display mode
Defines the mode of FFmpeg's [`showwaves`](https://ffmpeg.org/ffmpeg-filters.html#toc-showwaves) filter directly. 

Each press toggles between [`p2p`](https://youtu.be/8nN_dsIJc1A?si=QnbElc2M-vwoSwxO), [`line`](https://youtu.be/9v1sCOAtkH8?si=3c8huWGwPD9sOlZf), [`cline`](https://www.youtube.com/watch?v=V7Xgpi4eJYQ&list=PLT89WYRFupd6vymY5uj8JItCTJaAINLAG&index=1), and [`point`](https://youtu.be/kckbRUXvaPA?si=giI9m45azu8MQwUW&t=2177).

# [F] - Configure the audio channels
This allows you to select one of the imported channels and change the `Label Text`, `Aplification`, and `Wave Color` settings.

![config](https://github.com/user-attachments/assets/5a902923-7540-4b18-8666-ab8834a514a6)

## [L] - Label Text
This will pop up a small text box that allows you to directly set the text of the label for the selected channel.

![LabelText](https://github.com/user-attachments/assets/ac5be7a7-5ee4-48ef-a09f-f0b848ae0d3f)

## [A] - Amplification
This will pop up a small number box that allows you to directly set the amplfication (gain) for the selected channel.

![Amplification](https://github.com/user-attachments/assets/bad2ab6b-0398-4f06-b9b6-87ed635ab34d)

## [W] - Wave Color
This will pop up a color picker that allows you to directly set the color of the waveform for the selected channel.

![Color](https://github.com/user-attachments/assets/4fd660c0-2893-40b0-9ce1-41eca635afd0)

# [G] - Global configuration
This configures settings for bulk channels.

![global](https://github.com/user-attachments/assets/e462170b-ad6b-40ce-a3a1-b3d6aef43d2f)

## [L] - Label Text
For variety, two basic presets and other options are provided, where `$` stands for the channel number.

![labelmacro](https://github.com/user-attachments/assets/b7dfaa88-6641-4d24-b3ec-8a11ef8727e9)

### [1] - "Channel No. $"
\!\[channel$\]\(https://github.com/user-attachments/assets/cb5d7dd4-0091-4358-b7e9-2037d95696a6\)

### [2] - "Channel #$"

### [3] - Use the name of the file
The label texts are set to the same as the file name.

### [4] - Custom
It works exactly the same as individual changes, with one small text box, but `$` is replaced with the channel number.

### [5] - Clear
Remove label text from all channels.

## [A] - Amplification
Same as [above](https://github.com/HeeminTV/NSOVVG/wiki/Options#a---amplification).

## [W] - Wave Color
Same as [above](https://github.com/HeeminTV/NSOVVG/wiki/Options#w---wave-color).

# [N] - New project
Clears all currently loaded channels and settings.


