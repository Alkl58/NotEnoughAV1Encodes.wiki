![](https://i.imgur.com/J5D1eRO.jpg)

# Welcome to the NotEnoughAV1Encodes wiki!


## Installation:
1. Install [Microsoft .NET Framework](https://dotnet.microsoft.com/download/dotnet-framework/net472) and [Microsoft Visual C++](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads)
2. Download NEAV1E from the [Github Release Tab](https://github.com/Alkl58/NotEnoughAV1Encodes/releases) (setup recommended)
3. Install / Extract NotEnoughAV1Encodes
4. Start the Program → Click Yes when the program asks to install missing dependencies. (It is recommended to install ffmpeg and aomenc)


## Usage:
The usage of NEAV1E should be pretty similar to HandBrake.

Here is a YouTube Tutorial:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=kDUvzdjrPvY
" target="_blank"><img src="http://img.youtube.com/vi/kDUvzdjrPvY/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="380" height="280" border="10" /></a>
 

1. Open NotEnoughAV1Encodes.exe
2. Select your video file / set video output
3. Select the chunk length in seconds.
4. Edit the encoding settings. (You can save the settings by clicking on "Save Settings". Saving/Loading multiple presets is possible!)
5. Click on "Start Encode".

## Other Information:

* NEAV1E has a resume feature, with which you can resume cancelled encodes. (unfinished chunks will be overwritten!)
* If you press on cancel, the program will terminate ALL aomenc/rav1e/SVT-AV1 and ffmpeg processes. Don't press it if you have other encodes/instances running!
* SVT-AV1 encoding is limited to one instance. This limitation can be overwritten in the program settings.
* If you experience framelosses you may have a slightly corrupted video. Using the option "Reencode Lossless" might help with this issue. (Video will be reencoded - this may take a lot of disk space)