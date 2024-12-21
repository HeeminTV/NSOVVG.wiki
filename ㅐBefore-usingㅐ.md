Before running this script, some **preparations** are required.

Don't worry, most of 'em are built right into **Windows 10 and later**!

# Installing FFmpeg
**NSOVVG** requires [**FFmpeg**](https://ffmpeg.org/) to render the video.

**`ffmpeg.exe`** is required for rendering, `ffplay.exe` is only required for previewing, and `ffprobe.exe` is required to display progress during rendering.

The installation process is very simple. Just put all the FFmpeg sets in your `%PATH%`. (Usually, it's `C:\Windows\System32\`.)

If you don't understand what this means, you can just put them in the same directory as `NSOVVG.bat`.

# Windows built-in scripters
Sometimes some built-in scripters are not found in Windows. (Usually [PowerShell](https://es.wikipedia.org/wiki/PowerShell) does.)

**NSOVVG** requires following scripters installed on your pc.

* [PowerShell](https://learn.microsoft.com/ko-kr/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4)
* CScript / VBScript / WScript - In almost all cases **this should work**. If it doesn't, your `%PATH%` environment variable is **corrupt**.
* [wmic](https://techcommunity.microsoft.com/blog/windows-itpro-blog/how-to-install-wmic-feature-on-demand-on-windows-11/4189530)

@echo off
TITLE NSOVVG Windows Built-in scripters validator
wmic cpu get name >nul 2>nul
if %errorlevel% equ 9009 ( echo ERROR: Couldn't find `wmic` on your pc [1/3] ) else ( echo OK: Found `wmic` on your pc [1/3] )
powershell -Command Write-Host $PSVersionTable.PSVersion.Major >nul 2>nul
if %errorlevel% equ 9009 ( echo ERROR: Couldn't find `powershell` on your pc [2/3] ) else ( echo OK: Found `powershell` on your pc [2/3] )
CSCRIPT //b >nul 2>nul
if %errorlevel% equ 9009 ( echo ERROR: Couldn't find `cscript` on your pc [3/3] ) else ( echo OK: Found `cscript` on your pc [3/3] )
echo You can now close this window.
pause >nul

If you don't want to bother checking all of this one by one, try running the following code:
```BAT
@echo off
TITLE NSOVVG Windows Built-in scripters validator
wmic cpu get name >nul 2>nul
if %errorlevel% equ 9009 ( echo ERROR: Couldn't find `wmic` on your pc [1/3] ) else ( echo OK: Found `wmic` on your pc [1/3] )
powershell -Command Write-Host $PSVersionTable.PSVersion.Major >nul 2>nul
if %errorlevel% equ 9009 ( echo ERROR: Couldn't find `powershell` on your pc [2/3] ) else ( echo OK: Found `powershell` on your pc [2/3] )
CSCRIPT //b >nul 2>nul
if %errorlevel% equ 9009 ( echo ERROR: Couldn't find `cscript` on your pc [3/3] ) else ( echo OK: Found `cscript` on your pc [3/3] )
echo You can now close this window.
pause >nul
```


