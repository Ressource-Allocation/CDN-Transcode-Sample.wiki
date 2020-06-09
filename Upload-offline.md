This functionality has been add to have a second type of transcoding.
To create this one, we create a new endpoint and a new button on the website.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/doc/diagrams/upload%20toffline.png)<br/>
**Figure 1** -

## How we added it

We add a new node<sup>[1]</sup> to able the software an offline transcoding. Despite this new node, the code is the same as the online transcoding one. We check first create a new ZK state node to know in which state the video is (pending, process or ). If the video isn't processed, he automatically start transcoding for DASH. At the end, the ZK State change, and he close the ZKState node.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/doc/diagrams/upload-offline.png)<br/>
**Figure 2** - Sequence diagram upload offline transcoding

## How to use it 

When you want to upload a video, you have now two button. Simply click on the upload offline.