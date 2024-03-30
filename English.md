## General
Media players on Android devices can't play some formats e.g. `avi` or with `DTS`-audio. This docker-container allows to repack a source video file by changing media container or a codec of audio tracks. Since the video stream is untouched, a file is repacked within a couple of minutes even on weak hardware. Underhood the tool uses `ffmpeg`.

![image](https://github.com/little-brother/ffmpeg-video-repacker/assets/20204037/cc131429-2200-4301-a685-a59cd6fc72ec)<br>
_Repack example. You can change an running command._

## Installation 
As example on Synology DSM 6.x but you can install the tool on any device with Docker. 

1. Open `Package Center` and install `Docker`.
2. Download `ffmpeg-video-repacker` from [Releases](https://github.com/little-brother/ffmpeg-video-repacker/releases/latest).
3. In Docker open `Image` > `Add` > `Add From File`, choose `ffmpeg-video-repacker`and run container with `Advanced Settings`: on `Port Settings`-tab set `777` for `80`-port and on `Volume`-tab add your media folder with `/mnt/media` as mount path.
4. The tool is available on `http://your-NAS-ip:777`.

## How to build
You need Docker on your PC to build it.
```
su root
docker build -t lb/ffmpeg-video-repacker:v1 .
docker save --output ffmpeg-video-repacker lb/ffmpeg-video-repacker:v1
chmod 777 ffmpeg-video-repacker
```