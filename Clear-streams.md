To enable some test, like the one dealing with offline transcoding, we need from time to time to remove all the transcoded videos.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/screenshot_clear.png)<br/>
**Figure 1** -

## How we added it

This is a totally new functionality. To create this one, we take the name of all video, after we check if the video is already transcode (zk state at processed) to finaly delete the node in zookeeper and remove the stream.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/clear.png)<br/>
**Figure 2** - Clear method

## How to use it

Simply click on the button to delete all transcoded video. When the clear is complete, you will see all video cleared in the result field.