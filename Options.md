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
darkerbg=    - When importing background media, determine whether to darken it for waveform readability. If so, 'on', otherwise 'off'.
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
Loads the master audio to be used in the video. 

`*.wav;*.mp3` files are supported.

# [C] - Choose the audio channels
Loads audio files for the waveform to appear in the video. Multiple selection is possible and `*.wav;*.mp3` files are supported.

# [D] - Change display mode
Defines the mode of FFmpeg's [`showwaves`](https://ffmpeg.org/ffmpeg-filters.html#toc-showwaves) filter directly. 

Each press toggles between [`p2p`](https://youtu.be/8nN_dsIJc1A?si=QnbElc2M-vwoSwxO), [`line`](https://youtu.be/9v1sCOAtkH8?si=3c8huWGwPD9sOlZf), [`cline`](https://www.youtube.com/watch?v=V7Xgpi4eJYQ&list=PLT89WYRFupd6vymY5uj8JItCTJaAINLAG&index=1), and [`point`](https://youtu.be/kckbRUXvaPA?si=giI9m45azu8MQwUW&t=2177).

# [F] - Configure the audio channels
This allows you to select one of the imported channels and change the `Label Text`, `Aplification`, and `Wave Color` settings.

![config](https://github.com/user-attachments/assets/5a902923-7540-4b18-8666-ab8834a514a6)

## [L] - Label text
This will pop up a small text box that allows you to directly set the text of the label for the selected channel.

![image](https://github.com/user-attachments/assets/1209e8e4-2853-4839-8f00-4255c2d5421d)

## [A] - Amplification
This will pop up a small number box that allows you to directly set the amplfication (gain) for the selected channel.

![Amplification](https://github.com/user-attachments/assets/bad2ab6b-0398-4f06-b9b6-87ed635ab34d)

## [W] - Wave color
This will pop up a color picker that allows you to directly set the color of the waveform for the selected channel.

![image](https://github.com/user-attachments/assets/9671357a-6376-40a0-9368-2e2424b15930)

# [G] - Global configuration
This configures settings for bulk channels.

![global](https://github.com/user-attachments/assets/e462170b-ad6b-40ce-a3a1-b3d6aef43d2f)

## [L] - Label text
For variety, two basic presets and other options are provided, where `$` stands for the channel number.

![labelmacro](https://github.com/user-attachments/assets/b7dfaa88-6641-4d24-b3ec-8a11ef8727e9)

### [1] - "Channel No. $"
![image](https://github.com/user-attachments/assets/495e2179-dc71-422f-937c-15c0dcc32649)

### [2] - "Channel #$"
![image](https://github.com/user-attachments/assets/2953e07b-ff04-4980-864e-037485b591f3)

### [3] - Use the name of the file
The label texts are set to the same as the file name.

![image](https://github.com/user-attachments/assets/02fed0d8-ab02-46c7-afc1-42e26cab2eb4)

### [4] - Custom
It works exactly the same as individual changes, with one small text box, but `$` is replaced with the channel number.

![image](https://github.com/user-attachments/assets/0bd393ec-bc01-40e3-b929-b8b86856b45d)

![image](https://github.com/user-attachments/assets/5c654085-cb5f-49b9-a430-ed39c786dc82)

### [5] - Clear
Removes label text from all channels.
![image](https://github.com/user-attachments/assets/0c6b582d-afe1-46f3-959e-c87447f32a01)

## [A] - Amplification
Same as [above](https://github.com/HeeminTV/NSOVVG/wiki/Options#a---amplification).

## [W] - Wave color
Same as [above](https://github.com/HeeminTV/NSOVVG/wiki/Options#w---wave-color).

## [R] - Reorder the channels
This option simply allows you to reorder the loaded channels.

![jinsan-removebg-preview](https://github.com/user-attachments/assets/88b09c1a-a76c-4084-a14c-23065c8a88ac)

## [N] - Remove the last channel
Removes the last loaded channel.

# [N] - New project
Clears all currently loaded channels and settings.

# [I] - Import [VGM](https://github.com/maxim-zhao/SidWizPlus/blob/cd330363fd8220ee3a0c5f0ea81e6b097534dbb3/SidWiz/SidWizPlusGUI.cs#L255) file
This imports files like `.nsf`, `.vgm`, `.sap` and automatically **separates the channels** into wav files.

When you first use this option, **NSOVVG** will ask you if you want to install some [external software](https://github.com/maxim-zhao/multidumper/). If you choose `No`, it will not proceed any further, as this software will take care of **all the processes**.

![image](https://github.com/user-attachments/assets/025050fe-97e3-4bb7-b49d-0b3f7d48eda6)

If you choose `Yes`, **NSOVVG** will automatically install [`multidumper`](https://github.com/maxim-zhao/multidumper/) into its your working directory and proceed with the original steps.

## Supported file formats
(Format informations are brought from [vgmpf](https://www.vgmpf.com/Wiki/).)

* `.ay` - is the format used to house the ripped audio code for the [AY-3-8910](https://www.vgmpf.com/Wiki/index.php?title=AY-3-8910) series of audio chips. These 3-voice programmable sound generators were developed by [General Instrument](https://www.vgmpf.com/Wiki/index.php?title=General_Instrument).

* `.gbs` - is a compact sound module file for ripped Game Boy sound.

* `.gym` - is a sound format (similar to NSF) for the Sega Genesis.

* `.hes` - is a sound format (similar to NSF) for the Sega Genesis.

* `.kss` -  was originally designed to house ripped audio code from the various [MSX](https://www.vgmpf.com/Wiki/index.php?title=MSX) computer systems, but can also house Sega [Master System](https://www.vgmpf.com/Wiki/index.php?title=Master_System) and [Game Gear](https://www.vgmpf.com/Wiki/index.php?title=Game_Gear) audio.

* `.nsf` - is a container format, designed by Kevin Horton, that holds audio code ripped from the ROMs of games for the Nintendo Entertainment System.

* `.nsfe` - is just a regular [NSF](https://www.vgmpf.com/Wiki/index.php?title=NSF) file with a special wrapper. The wrapper allows for additional meta data for each song including titles, artists, and timing, as well as volume manipulation, a custom play list, exclusion of undesirable tracks, and a few other additions.

* `.sap` - contains the machine code instructions for creating the sound effects and music for an 8-bit Atari program.

* `.sfm`

* `.sgc` - is an audio format that stores sections of audio software. It was originally designed to accommodate the [Master System](https://www.vgmpf.com/Wiki/index.php?title=Master_System), [Game Gear](https://www.vgmpf.com/Wiki/index.php?title=Game_Gear), and [ColecoVision](https://www.vgmpf.com/Wiki/index.php?title=ColecoVision), but technically allows for any platform that utilizes a Z80 processor and an [SN76489](https://www.vgmpf.com/Wiki/index.php?title=SN76489) audio chip.

* `.spc` - holds SNES game music.

* `.vgm` - logs the audio instructions sent to a wide variety of audio chips used in 8 and 16-bit video game consoles, arcade consoles, home computers, and even pinball machines.

* `.vgz` - is basically the same thing as [`.vgm`](https://www.vgmpf.com/Wiki/index.php?title=VGM).

* `.spu`

## Configure VGM rendering settings
If you choose one of the files in the above file format, **NSOVVG** will pop one of the following two windows, depending on the situation.

If there's only one subsong in the file: ![image](https://github.com/user-attachments/assets/fe3c5a30-9ed3-476a-93d1-d3a0711590cd)

If there are more than two subsongs in the file: ![image](https://github.com/user-attachments/assets/e50dd4a8-1f53-4e7f-8ea2-368c7846c44f)

Basically, setting the desired values ​​for `Subsong No.` and `Length` (in seconds) are both the same.

However, if there are more than two subsongs in the file, you will get a button **`Make Full Soundtrack Video`**.

## Normal rendering
![image](https://github.com/user-attachments/assets/44e6f2f7-99bf-411e-829b-0fd1fc0d7f4f)

When you press the `Confirm` button, rendering will start immediately with the settings you have set.

After that, the channels will be loaded and ready to render!

## Full soundtrack rendering
![image](https://github.com/user-attachments/assets/d950ee48-e2fc-4e94-bb81-b44107957a08)

This feature allows you to easily create a [Full Soundtrack Oscilloscope View](https://youtu.be/Jg_7hnQqrpA?si=HxrwW9bW3kmRxgjx) without any additional work.

You can uncheck some of the checkboxes to exclude sound effects.

You can also set the length of each track by double clicking on the `Length` entry for that track.

![image](https://github.com/user-attachments/assets/0b5d4f09-95d0-41f1-9a5c-acfc9172680e)

When you press `Confirm`, it will show you the required disk space and the rendering will start!

After that, it will automatically load the channels and be ready to render them to video.

# [V] - Vidoe settings
Shows settings for the entire video and let you configure 'em.

## [I] - Background image / video
Loads media to use as background. `*.png;*.jpg;*.mp4;*.jpeg;*.avi` files are supported.

## [C] - Background color
This will pop up a color picker that allows you to directly set the color of background.

![image](https://github.com/user-attachments/assets/2c70a178-4d28-45df-a03e-59343a3fc4e5)

## [S] - Use software / hardware rendering for this time 
Chooses between hardware rendering (GPU) and software rendering (CPU).

## [W] - Configure channel array
Configures the number of channels to be included in the left or right column.

![image](https://github.com/user-attachments/assets/2f4eb083-143a-4ffe-b3aa-135dc7d39751)

![image](https://github.com/user-attachments/assets/9641d0ac-0667-4a7d-87ae-bc207357ad38)

The `Vertical` button stacks all channels vertically.

![image](https://github.com/user-attachments/assets/d5ddf67a-bd83-4f05-bd2c-841d1c6adbc1)

## [T] - Font configuration
Sets the font to use for channel labels.

![image](https://github.com/user-attachments/assets/eb42c9d8-d784-4b6f-b4e1-1b47a6e7bf13)

## [R] - Change video resolution, FPS
Literally configures basic video settings.

![image](https://github.com/user-attachments/assets/f31a1dac-871a-48e3-9d1a-490bc9ca388e)

# [H] - Help
Shows this help page.

![help](https://github.com/user-attachments/assets/d614fc76-ac68-47d6-886f-184ee8bd785b)

# [R] - Render!
Asks whether to render or preview the current project as a video.

![image](https://github.com/user-attachments/assets/81f75ba5-d661-4612-b9c7-cddbeae9135b)

## [R] - Render!
Renders your project to **an actual video**.

![image](https://github.com/user-attachments/assets/62f44a17-f232-4744-8147-06bdfafafdcf)

## [P] - Preview
Displays preview video of current project using [FFplay](https://www.ffmpeg.org/ffplay.html).

![image](https://github.com/user-attachments/assets/dc507dd6-6be1-41fd-a94c-aa798695a085)

