To enable some test, like the one dealing with offline transcoding, we need from time to time to remove all the transcoded videos.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/screenshot_clear.png)<br/>
**Figure 1** -

## How we added it

This is a totally new functionality. To create this one, we take the name of all videos, then we check if the video is already transcoded (which is indicated by the Zookeper state == processed) and finally delete the node in zookeeper and remove the stream.

** aa: quel est "the" node? **

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/clear.png)<br/>
**Figure 2** - Clear method

## How to use it

Simply click on the appropriate button to delete all transcoded video. When the clear is complete, you will see all video cleared in the result field.

** aa: quel est le nom du bouton? **