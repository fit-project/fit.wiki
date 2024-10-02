Since the version 2 of FIT we have been using [Qt Multimedia](https://doc.qt.io/qt-6/qtmultimedia-index.html) for screen video and audio recording. However, each OS handles speakers in its own way, so to record audio in the same way you need to install third-party software, in particular for **Windows and macOS**: 
1. [VB-CABLE Virtual Audio Device](https://vb-audio.com/Cable/) to handle speaker driver (currently, a free version is available for both Windows and macOS);
2. [FFmpeg](https://ffmpeg.org/) used to join the recorded audio and video files.

Below are the steps to install/uninstall and configure these software.

# Windows and macOS
## 1 Install FFmpeg
To install the FFmpeg go to [ffmpeg.org](https://www.ffmpeg.org/download.html) download the package according to your OS and follow the instructions.
## 2 Install VB-CABLE
To install the VB-CABLE virtual audio device go to [vb-audio.com](https://vb-audio.com/Cable/) download the package according to your OS and follow the instructions.
## 3 Set VB-CABLE as main output speaker

**Don't worry if when you activate VB-CABLE you don't hear the audio, it means it's working.**

When you enable VB-CABLE, you won't hear the audio output from your speakers or headphones, as the audio is being sent to a virtual cable instead of your usual output device. In case you want to monitor or hear the sound again, you can configure a "listening" device or check the routing settings within your sound control panel. But yes, the absence of sound in this case typically means it’s functioning correctly, directing the audio to the virtual destination.<br>

<table style="border: 0px;">
<tr>
<th>**Windows 11**</th>
<th>**macOS**</th>
</tr>
<tr>
<td>
<a href="https://www.youtube.com/watch?v=e9ftyvtICW8"><img src="https://github.com/user-attachments/assets/595fe484-26dd-4402-a2a3-922e583dadbb" alt="Set VB-CABLE as main output speaker on Windows 11" ></img></a>
</td>
<td>
<a href="https://www.youtube.com/watch?v=IV_Cu6eFpXY"><img src="https://github.com/user-attachments/assets/9b5fe512-d61b-4014-827a-ad02b9bccc77" alt="Set VB-CABLE as main output speaker on macOS" ></img></a>
</td>
</tr>
</table>

## 4 Uninstall VB-CABLE on macOS
### Automatic way
Run the script below created by [@remarkablemark](https://github.com/remarkablemark/vb-cable-uninstall-macos)

`sudo /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/remarkablemark/vb-cable-uninstall-macos/master/uninstall.sh)"`

### Manual way(*)

1. Delete the _VBCable.driver_ directory from the _/Library/Audio/Plug-Ins/HAL/_ directory:

`sudo rm -rf /Library/Audio/Plug-Ins/HAL/VBCable.driver/`

2. Verify the directory is no longer there:

`find /Library/Audio/Plug-Ins/HAL/ -type d -iname 'vbcable*' -maxdepth 1`

3. Delete the _VB-CABLE Control Panel.app_ file from the _/Applications/VB-Audio/_ directory:

`rm '/Applications/VB-Audio/VB-CABLE Control Panel.app'`

4. **OR** delete the entire _/Applications/VB-Audio/_ directory: 

`rm -rf /Applications/VB-Audio/`

5. Delete the _com.vbaudio.vbcable.plist_ file from the _/Library/Preferences/_ directory:

`sudo rm -rf /Library/Preferences/com.vbaudio.vbcable.plist`

6. Delete the _com.vbaudio.vbcableagent.plist_ file from the _/Library/LaunchDaemons/_ directory:

`sudo rm -rf /Library/LaunchDaemons/com.vbaudio.vbcableagent.plist`

**(*)Copied from [remarkablemark.org](https://remarkablemark.org/blog/2020/12/31/uninstall-vb-cable-mac/)**