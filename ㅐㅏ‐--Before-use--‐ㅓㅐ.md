Before running this script, some **preparations** are required.

Don't worry, most of 'em are built right into **Windows 10 and later**!

# Installing FFmpeg
**NSOVVG** requires [**FFmpeg**](https://ffmpeg.org/) to render the video.

**`ffmpeg.exe`** is required for rendering, `ffplay.exe` is only required for previewing, and `ffprobe.exe` is required to display progress during rendering.

The installation process is very simple. Just put all the FFmpeg sets in your `%PATH%`. (Usually, it's `C:\Windows\System32\`.)

If you don't understand what this means, you can just put them in the same directory as `NSOVVG.bat`.

# Windows built-in scripter
Sometimes some built-in scripters are not found in Windows. (Usually [PowerShell](https://es.wikipedia.org/wiki/PowerShell) does.)

**NSOVVG** requires following scripters installed on your pc.

* [PowerShell](https://learn.microsoft.com/ko-kr/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4)
* [VBScript](https://answers.microsoft.com/en-us/windows/forum/all/enabling-vbscript/9c865038-bde3-4171-a406-e43b8bc6ac28)
* CScript - In almost all cases **this should work**. If it doesn't, your `%PATH%` environment variable is **corrupt**.
* [wmic](https://techcommunity.microsoft.com/blog/windows-itpro-blog/how-to-install-wmic-feature-on-demand-on-windows-11/4189530)


