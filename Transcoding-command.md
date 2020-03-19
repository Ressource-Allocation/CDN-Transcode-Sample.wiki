The transcoding command uses the **ffmpeg** executable which documentation can be found [here](https://ffmpeg.org/ffmpeg.html)

The command is constructed by the method `GetABRCommand` defined in the [`abr_hls_dash.py`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/abr_hls_dash.py) Python script file.

It transcodes the video file in every configurations possible listed in this tuple.

```python
RENDITIONS_SAMPLE = (
    # resolution  bitrate(kbps)  audio-rate(kbps)
    [3840, 2160, 14000000, 192000],
    [2560, 1440, 10000000, 192000],
    [1920, 1080, 5000000, 192000],
    [1280, 720, 2800000, 192000],
    [842, 480, 1400000, 128000],
    [640, 360, 800000, 128000]
)
```

For instance, the included video file _bbb_sunflower_1080p_30fps_normal.mp4_, which is in 1080p, will be transcoded simultaneously into 4 streams: 1080p, 720p, 480p, 360p.

_TODO: Go further into the ffmpeg command construction explanation_

The command executed to transcode this file is then quite large.

```shell
/usr/bin/ffmpeg -hide_banner -y -i /var/www/archive//bbb_sunflower_1080p_30fps_normal.mp4 -c:v libx264 -profile:v main -sc_threshold 0 -strict -2 -g 30 -keyint_min 30 -map 0:v -b:v:0 5000k -s:v:0 1920x1080 -maxrate:0 5350k -bufsize:0 7500k -an -map 0:v -b:v:1 2800k -s:v:1 1280x720 -maxrate:1 2996k -bufsize:1 4200k -an -map 0:v -b:v:2 1400k -s:v:2 842x480 -maxrate:2 1498k -bufsize:2 2100k -an -map 0:v -b:v:3 800k -s:v:3 640x360 -maxrate:3 856k -bufsize:3 1200k -an -f dash -use_timeline 1 -use_template 1 -seg_duration 2 -y /var/www/dash/bbb_sunflower_1080p_30fps_normal.mp4/index.mpd
```

_- Written on the 2020-03-19_