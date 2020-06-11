To enable some test, like the one dealing with offline transcoding, we need from time to time to remove all the transcoded videos.

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/screenshot_clear.png)<br/>
**Figure 1** -

## How we added it

This is a totally new functionality. To create this one, we take the name of all videos, then we check if the video is already transcoded (which is indicated by the Zookeper state == processed) and finally delete the node in zookeeper and remove the stream.

**aa: qu'est-ce que le nœud in Zookeper. Je vous prie d'expliquer qu'est-ce qu'un nœud Zookeper dans la section "Cluster Architecture", quand vous parlez de Zookeper. Ce n'est pas nécessaire que vous soyez exactes, juste vous pouvez écrire ce que vous avez compris (qui évidemment correspond à ce qu'il suffit de comprendre pour faire marcher votre projet).**

![](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/raw/master/doc/diagrams/clear.png)<br/>
**Figure 2** - Clear method

## How to use it

Simply click on the button to delete all transcoded video. When the clear is complete, you will see all video cleared in the result field.