The docker cluster being deployed here can be represented this way.

![Cluster architecture](https://raw.githubusercontent.com/Ressource-Allocation/CDN-Transcode-Sample/master/doc/diagrams/cluster-architecture.png)  
**Figure 1** - Diagram of the cluster. CDN, Redis, Kafka, VoD, Zookeper are Docker containers. All the rest are volumes. The core Docker containers in this project are CDN and VoD.

## Services details

In brief, CDN takes the role of the web server: it provides a web page to clients from where they can decide to play the video, and also send the various video chunks. The actual transcoding is performed by VoD. Indeed, in the online-transcoding configuration, while providing video chunks to the client, CDN instructs VoD to transcode. To do so, it sends appropriate messages via the messaging functions provided by Kafka. In the offline-transcoding mode, that we added in this fork of the project, we also rely on VoD to transcode the video chunks.

**aa: Est le paragraphe ci-dessus correct?**

### Redis service

It is executed from the latest [official Redis image](https://hub.docker.com/_/redis) from the Docker Hub.  
Redis is an in-memory data structure project implementing a distributed, in-memory key-value database with optional durability.<sup>[1]</sup>

### Zookeeper service

It is executed from the latest [official Zookeeper image](https://hub.docker.com/_/zookeeper) from the Docker Hub.  
Apache Zookeeper is essentially a service for distributed systems offering a hierarchical key-value store, which is used to provide a distributed configuration service, synchronization service, and naming registry for large distributed systems.<sup>[2]</sup>

In this project, Zookeper is used to keep some _state_ information. For instance, Zookeper keeps track, for each video, whether it has already been transcoded, or is it currently being transcoded, etc.

**aa: Est mon paragraphe précédent correct?**

### Kafka service

It is executed from the latest [Kafka image](https://hub.docker.com/r/wurstmeister/kafka) from the Docker Hub.  
Apache Kafka is a stream-processing software platform that aims to provide a unified, high-throughput, low-latency platform for handling real-time data feeds.<sup>[3]</sup>

### CDN service

It is one of the two core Docker containers of this project. It is executed from a local image named **ovc_cdn_service** whose Dockerfile is located in the `/cdn-server/` directory ([here](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/cdn-server/Dockerfile)) and uses the [openvisualcloud/xeon-ubuntu1804-media-nginx:20.3.1](https://hub.docker.com/r/openvisualcloud/xeon-ubuntu1804-media-nginx) Docker image.  
The **ovc_cdn_service** image is constructed by the execution of the [`/cdn-server/build.sh` script](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/cdn-server/build.sh) (which calls [`/script/build.sh`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/script/build.sh)).

_[WIP] Something, somewhere, is mounting volumes onto it._

| Name | Host path | Mount path | More |
|---------|-----------------------------------|------------------|---------------------------------|
| archive | <repository>/volume/video/archive | /var/www/archive |  |
| dash | <repository>/volume/video/dash | /var/www/dash |  |
| hls | <repository>/volume/video/hls | /var/www/hls |  |
| html | <repository>/volume/html | /var/www/html | read-only |
| log | /var/log/nginx | /var/www/log | read-only |
| secrets |  | /var/run/secrets | secret: self-signed-certificate |

When deployed, it is executed with the command `bash -c /home/main.py&/usr/local/sbin/nginx`.
This executes [`/cdn-server/main.py`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/cdn-server/main.py) in the background and keeps the CT alive until the nginx service stops.  

**aa: What is CT?**

The service's roles are therefore to:

- handle the web server, ie. the web page containing the video player and the tools to upload a video as well as any other HTTP request coming from an external client.
- perform some light tasks relative to the platform, like generating a thumbnail when a new video is uploaded.
- send notifications through the Kafka service, like alerting the VoD service when a file is requested.

### VoD service

It is the other core Docker container of this project. This is the **transcoding server** that is deployed when requesting at least one **vod** node when being asked by the execution of the _make_ command `start_kubernetes` (cf. [Deployment steps](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/wiki/Deployment#1-start-the-service)). It is executed from a local image named **ovc_software_transcode_service** whose Dockerfile is located in the `/xcode-server/software/` directory ([here](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/Dockerfile)) and uses the [openvisualcloud/xeon-ubuntu1804-media-ffmpeg:20.3.1](https://hub.docker.com/r/openvisualcloud/xeon-ubuntu1804-media-ffmpeg) Docker image.

The **ovc_software_transcode_service** image is constructed by the execution of the [`/xcode-server/software/build.sh` script](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/build.sh) (which calls [`/script/build.sh`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/script/build.sh)).

_[WIP] Something, somewhere, is mounting volumes onto it._

| Name | Host path | Mount path |
|---------|-----------------------------------|------------------|
| archive | <repository>/volume/video/archive | /var/www/archive (here are the mp4 and thumbnail files) |
| dash | <repository>/volume/video/dash | /var/www/dash |
| hls | <repository>/volume/video/hls | /var/www/hls |

`archive` is the "source" folder, where videos are before being transcoded. After transcoding, chunks are stored in `dash` and `hls` folder-

When deployed, it is executed with the command `bash -c /home/main.py`.
This executes [`/xcode-server/software/main.py`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/main.py) in the foreground and keeps the CT alive until it is manually stopped (infinite loop).  
The service's role is to transcode a video when the associated stream (DASH or HLS) is requested. For more information on the transcoding process, refer to the pages related to transcoding of the [Observation section](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/wiki/Observations).

_- WIP - Last edited on April 26, 2020_

[1]: https://en.wikipedia.org/wiki/Redis
[2]: https://en.wikipedia.org/wiki/Apache_ZooKeeper
[3]: https://en.wikipedia.org/wiki/Apache_Kafka