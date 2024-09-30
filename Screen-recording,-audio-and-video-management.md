Since the version 2 of FIT we have been using [Qt Multimedia](https://doc.qt.io/qt-6/qtmultimedia-index.html) for screen video and audio recording. However, each OS handles speakers in its own way, so to record audio in the homogeneous way you need to install third-party software, in particular: 
1. [VB-CABLE Virtual Audio Device](https://vb-audio.com/Cable/) to handle speaker driver (currently, a free version is available for both Windows and Mac);
2. [FFmpeg](https://ffmpeg.org/) used to join the recorded audio and video files.

Below are the steps to install/uninstall and configure these software.

# 1 Install VB-CABLE
To install the VB-CABLE virtual audio device go to [vb-audio.com](https://vb-audio.com/Cable/) download the package according to your OS and follow the instructions.
# 2 Uninstall VB-CABLE
## 2.1 On MAC
## 2.2 On Windows