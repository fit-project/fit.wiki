From version 2 of FIT, [Qt Multimedia](https://doc.qt.io/qt-6/qtmultimedia-index.html)  is used for screens video recording. For the speaker audio recording we have utilized always QtMultimedia, but since each OS handles speaker audio in a proprietary way,  we have used third-party software like [VB-CABLE Virtual Audio Device](https://vb-audio.com/Cable/) for the audio driver managment (currently, a free version is available for both Windows and Mac) and [FFmpeg](https://ffmpeg.org/) used to combine the recorded audio and video files.

# Install VB-CABLE
# Uninstall VB-CABLE
## On MAC
## On Windows