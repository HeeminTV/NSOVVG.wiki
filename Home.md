# NSOVVG - Not Serious Oscilloscope View Video Generator
**NSOVVG** is a simple oscilloscope view video render that is written in **100%** batch script.

Although written in a poor programming language, it provides a pseudo-GUI by including user-friendly features such as a channel selection window and color picker.

It also actually uses some Windows built-in software like powershell, vscript, etc.

I actually feel a little guilty calling this a “generator”. FFmpeg provides a built-in filter called [`showwaves`](https://trac.ffmpeg.org/wiki/Waveform), which literally takes the audio and generates a movie showing the waveforms.

This script is simply a **FFmpeg command generator** that uses it to help users use the [`showwaves`](https://trac.ffmpeg.org/wiki/Waveform) filter without any knowledge of FFmpeg syntax, in other words.

Development started around November 3, and on November 7, the script has been committed to this repository that provided a bit of a GUI.

![image](https://github.com/user-attachments/assets/85e13432-b184-428e-be85-2ad22aba5af2)

### Users are provided with very intuitive options. This software includes the following features:
- **Automatic GPU detection** for hardware encoding which makes your render fast.
- **Automatic channel sorting**.
- **Displays progress bar when rendering**.
- Can use all of **FFmpeg's built-in showwaves display modes**.