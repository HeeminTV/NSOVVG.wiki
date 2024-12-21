The main screen of **NSOVVG** has several options that respond immediately to keyboard input thanks to the [`CHOISE`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/choice) command.
![NSOVVG](https://github.com/user-attachments/assets/69d700ba-6e0c-4a69-82fb-b53c18def8b7)

"**Current Settings**" displays the global settings currently set for this project.

# [O] Open config file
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
