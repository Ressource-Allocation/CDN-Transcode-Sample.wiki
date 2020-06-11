**aa: Je changerai le titre: "Ingest videos and transcode offline"**


The online-transcoding mode was already implemented by the [original project](https://github.com/OpenVisualCloud/CDN-Transcode-Sample/wiki). In this fork we added a function to transcode videos offline, immediately after they are ingested by the CDN.
To create this one, we create a new endpoint and a new button on the main webpage of our CDN transcode software.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/upload%20toffline.png)<br/>
**Figure 1** -

## How we added it

We added a new node<sup>[1]</sup> to enable the software to perform transcoding offline. Despite this new node, the code is the same as the online transcoding one. We check first create a new Zookeper (ZK) state node to know in which state the video is (pending, process or ). If the video isn't processed, it automatically starts transcoding for DASH. At the end, the ZK State changes, and he close the ZKState node.

**aa: What is the name of the node? What does the node precisely mean in this context? Does it mean "docker image" or something else? Who is the "he" mentioned in the previous paragraph? What is the <sup>[1]</sup>? To what does it refer?**



![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/upload-offline.png)<br/>
**Figure 2** - Sequence diagram upload offline transcoding

**aa: Il y a un petit souci de charactères qui se chevauchent dans la partie basse de la figure**

## How to use it 

When you want to upload a video, you have now two buttons. Simply click on the upload offline.

**aa: Please write the name of these two buttons**