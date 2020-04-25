The docker cluster being deployed here can be schematized this way.

![Cluster architecture](https://raw.githubusercontent.com/Ressource-Allocation/CDN-Transcode-Sample/master/doc/diagrams/cluster-architecture.png)<br/>
**Figure 2** - Diagram of the cluster

## Services details

### Redis service

It is executed from the latest [official Redis image](https://hub.docker.com/_/redis) from the Docker Hub.  
Redis is an in-memory data structure project implementing a distributed, in-memory key-value database with optional durability.<sup>[1]</sup>

### Zookeeper service

It is executed from the latest [official Zookeeper image](https://hub.docker.com/_/zookeeper) from the Docker Hub.  
Apache Zookeeper is essentially a service for distributed systems offering a hierarchical key-value store, which is used to provide a distributed configuration service, synchronization service, and naming registry for large distributed systems.<sup>[2]</sup>

### Kafka service

It is executed from the latest [Kafka image](https://hub.docker.com/r/wurstmeister/kafka) from the Docker Hub.  
Apache Kafka is a stream-processing software platform which aims to provide a unified, high-throughput, low-latency platform for handling real-time data feeds.<sup>[3]</sup>

### CDN service

It is executed from a local image named **ovc_cdn_service** which Dockerfile is located in the `/cdn-server/` directory ([here](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/cdn-server/Dockerfile)) and uses the [openvisualcloud/xeon-ubuntu1804-media-nginx:20.3.1](https://hub.docker.com/r/openvisualcloud/xeon-ubuntu1804-media-nginx) Docker image.  
The **ovc_cdn_service** image is constructed by the execution of the [`/cdn-server/build.sh` script](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/cdn-server/build.sh) (which calls [`/script/build.sh`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/script/build.sh)).

[WIP] Something, somewhere, mounts volumes on it.

When deployed, it is executed with the command `bash -c /home/main.py&/usr/local/sbin/nginx`.
This executes [`/cdn-server/main.py`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/cdn-server/main.py) in the background and keeps the CT alive until the nginx service stops.
The service's roles are therefore:

- to handle the web server, ie. the web page containing the video player and the tools to upload a video
- to perform some light tasks relative to the platform, ie. generate a thumbnail when a new video is uploaded
- to send notifications through the Kafka service, ie. alert the VoD/live service when a file is requested

### VoD service

This is the transcoding server that is deployed when requesting at least one **vod** node when being asked by the execution of the _make_ command `start_kubernetes` (cf. [Deployment steps](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/wiki/Deployment#1-start-the-service)). It is executed from a local image named **ovc_software_transcode_service** which Dockerfile is located in the `/xcode-server/software/` directory ([here](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/Dockerfile)) and uses the [openvisualcloud/xeon-ubuntu1804-media-ffmpeg:20.3.1](https://hub.docker.com/r/openvisualcloud/xeon-ubuntu1804-media-ffmpeg) Docker image.  
The **ovc_software_transcode_service** image is constructed by the execution of the [`/xcode-server/software/build.sh` script](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/build.sh) (which calls [`/script/build.sh`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/script/build.sh)).

[WIP] Something, somewhere, mounts volumes on it.

When deployed, it is executed with the command `bash -c /home/main.py`.
This executes [`/xcode-server/software/main.py`](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/blob/master/xcode-server/software/main.py) in the foreground and keeps the CT alive until it is manually stopped (infinite loop).
The service's role is to transcode a video when the associated stream (DASH or HLS) is requested. For more information on the transcoding process, refer to the pages related to transcoding of the [Observation section](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/wiki/Observations).

## Docker PS of a running cluster

This table contains the result of the `sudo docker ps` command with an added **REPOSITORY** column from the `sudo docker image ls` command which allows to understand which local image is run by which service.
Some **COMMANDS** were not provided as they took too much space and were not relevant.  
The first five listed containers are the ones corresponding to the services above, the others are mostly only needed by Kubernetes.

| CONTAINER ID | IMAGE | REPOSITORY | NAMES | COMMAND |
|--------------|----------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| f2e840e1a504 | wurstmeister/kafka |  | k8s_kafka-service_kafka-service-6cdb58b9ff-hq87h_default_5650f1cd-da10-4059-94a6-1e62a35fbc0a_1 | start-kafka.sh |
| 86a9724f8cdd | redis |  | k8s_redis-service_redis-service-5bd66d7c69-x5mxt_default_662d3622-c82f-46b0-85f0-dc2f72906755_0 | docker-entrypoint.sh redis-server |
| a306695dbd31 | zookeeper |  | k8s_zookeeper-service_zookeeper-service-5c49ddd64c-4jrnv_default_91e7bd4e-14a7-42fd-9db2-42a7fecc781b_0 | /docker-entrypoint.sh zkServer.sh start-foreground |
| a6d50db41476 | f9376525a08a | ovc_cdn_service | k8s_cdn-service_cdn-service-7c9f6fcb4b-z2vvc_default_07647979-9b15-4e9b-81bc-8eb768479d13_0 | bash -c /home/main.py&/usr/local/sbin/nginx |
| 24f8c4c4d954 | c80a60537141 | ovc_software_transcode_service | k8s_vod0-service_vod0-service-856777d865-8n584_default_25b9f570-928e-4f4e-a4ed-8ce1e571fa54_0 | bash -c /home/main.py |
| 3b555e79229c | k8s.gcr.io/pause:3.1 |  | k8s_POD_redis-service-5bd66d7c69-x5mxt_default_662d3622-c82f-46b0-85f0-dc2f72906755_0 | /pause |
| d92f64c6af3b | k8s.gcr.io/pause:3.1 |  | k8s_POD_zookeeper-service-5c49ddd64c-4jrnv_default_91e7bd4e-14a7-42fd-9db2-42a7fecc781b_0 | /pause |
| 057c4cdda033 | k8s.gcr.io/pause:3.1 |  | k8s_POD_cdn-service-7c9f6fcb4b-z2vvc_default_07647979-9b15-4e9b-81bc-8eb768479d13_0 | /pause |
| 3e0f4edce65f | k8s.gcr.io/pause:3.1 |  | k8s_POD_kafka-service-6cdb58b9ff-hq87h_default_5650f1cd-da10-4059-94a6-1e62a35fbc0a_0 | /pause |
| 4ad044f4029b | k8s.gcr.io/pause:3.1 |  | k8s_POD_vod0-service-856777d865-8n584_default_25b9f570-928e-4f4e-a4ed-8ce1e571fa54_0 | /pause |
| 2a10fffcbd7e | eb516548c180 | k8s.gcr.io/coredns | k8s_coredns_coredns-5c98db65d4-nrjd6_kube-system_e02c573c-c9c2-421e-8849-b4caadf2e474_0 | ? |
| 08e9b564b1f0 | k8s.gcr.io/pause:3.1 |  | k8s_POD_coredns-5c98db65d4-nrjd6_kube-system_e02c573c-c9c2-421e-8849-b4caadf2e474_1 | /pause |
| c93c37dfec53 | eb516548c180 | k8s.gcr.io/coredns | k8s_coredns_coredns-5c98db65d4-ptxkm_kube-system_da63d562-60ee-4969-ac66-ed7114a35be2_0 | ? |
| f163ce751e88 | k8s.gcr.io/pause:3.1 |  | k8s_POD_coredns-5c98db65d4-ptxkm_kube-system_da63d562-60ee-4969-ac66-ed7114a35be2_0 | /pause |
| f9dd31f78823 | ff281650a721 | quay.io/coreos/flannel | k8s_kube-flannel_kube-flannel-ds-amd64-lm2hw_kube-system_089dbd15-f7db-4a71-96c5-3fb05eef5406_0 | ? |
| 7d5bc0e1d8df | 232b5c793146 | k8s.gcr.io/kube-proxy | k8s_kube-proxy_kube-proxy-8qq4d_kube-system_d6a66cb4-2d63-4d5c-921d-c5110b2d6149_0 | ? |
| b6cf6290d236 | k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-flannel-ds-amd64-lm2hw_kube-system_089dbd15-f7db-4a71-96c5-3fb05eef5406_0 | /pause |
| 8dae38bbc478 | k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-proxy-8qq4d_kube-system_d6a66cb4-2d63-4d5c-921d-c5110b2d6149_0 | /pause |
| 2a32a7117b4d | 5eb2d3fc7a44 | k8s.gcr.io/kube-apiserver | k8s_kube-apiserver_kube-apiserver-ubuntu-cassiopee_kube-system_0336e441b69626f95f884c43c0f6d0a8_0 | ? |
| 88084d489ea5 | k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-apiserver-ubuntu-cassiopee_kube-system_0336e441b69626f95f884c43c0f6d0a8_0 | /pause |
| e0a74209c3f9 | e77c31de5547 | k8s.gcr.io/kube-controller-manager | k8s_kube-controller-manager_kube-controller-manager-ubuntu-cassiopee_kube-system_44f6b9cce90e81a472520a3fb9751d10_0 | ? |
| 7dee268ea24e | 703f9c69a5d5 | k8s.gcr.io/kube-scheduler | k8s_kube-scheduler_kube-scheduler-ubuntu-cassiopee_kube-system_7d5d3c0a6786e517a8973fa06754cb75_0 | ? |
| 0364b4db4552 | 2c4adeb21b4f | k8s.gcr.io/etcd | k8s_etcd_etcd-ubuntu-cassiopee_kube-system_fe722ef260ba0b7b4f5f3a1367f43cb9_0 | ? |
| 672a3b86ef92 | k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-scheduler-ubuntu-cassiopee_kube-system_7d5d3c0a6786e517a8973fa06754cb75_0 | /pause |
| 09d0da23abf6 | k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-controller-manager-ubuntu-cassiopee_kube-system_44f6b9cce90e81a472520a3fb9751d10_0 | /pause |
| 00b2a9c0d89f | k8s.gcr.io/pause:3.1 |  | k8s_POD_etcd-ubuntu-cassiopee_kube-system_fe722ef260ba0b7b4f5f3a1367f43cb9_0 | /pause |

_- WIP - Created on April 25, 2020_

[1]: https://en.wikipedia.org/wiki/Redis
[2]: https://en.wikipedia.org/wiki/Apache_ZooKeeper
[3]: https://en.wikipedia.org/wiki/Apache_Kafka