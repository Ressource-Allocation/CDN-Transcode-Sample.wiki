This is the wiki for our Ressource-Allocation's fork of _CDN-Transcode-Sample_ by OpenVisualCloud.

_[Go to the wiki of the original project](https://github.com/OpenVisualCloud/CDN-Transcode-Sample/wiki)_

The goal with this project is to edit the source code and add the following features in order to take measures for research purposes:

1. Transcoding modes
    - Offline: Automatically transcode the video in all the available representations (aka resolutions), directly when it is ingested by the CDN, and permanently store of these representations.
    - Online: Store only the best resolutions and transcode the video on-the-fly, when a client is watching it. In this way we save storage but we need more CPU
2. Switch mode
    aa: ??

***

## Quick background

In 2018, more than 50% of the Internet's downstream traffic was dedicated to video content<sup>[1]</sup>. The number of content broadcasters, or content providers, such as Netflix, YouTube, Amazon Prime Video, is growing rapidly, and with the necessary resources in the core network to meet the growing demand for bandwidth. At the same time, the use of containerization to rapidly deploy and scale up programs developed as microservices is becoming more widespread. This practice allows for greater flexibility because the dependency of microservices on other programs is greatly reduced through the use of APIs, which guarantees a very high degree of flexibility in programming.. One of the most commonly used tools for setting up this kind of infrastructure is called Docker, an open-source solution that has been widely adopted by the industry.

![Edge computing infrastructure](https://upload.wikimedia.org/wikipedia/commons/b/bf/Edge_computing_infrastructure.png)  
**Figure 1** - Edge computing infrastructure

Thanks to the flexibility of microservices and in order to free up resources in the core network, the infrastructure generally adopted is **edge computing**. It consists in decentralizing part of the computing and storage units at the edge of the network, at the border of the access network. This reduces latency and frees up bandwidth in the core network.

In order to decentralize the load of their infrastructure, content providers set up or use Content Delivery Networks (CDNs) whose role is to move their content library to other areas. This principle is therefore taken up by edge computing, which goes further by deporting the CDN outside the core network.

## Lines of study

Edge nodes being restricted in terms of resources, conversely to the cloud part of the CDN, a compromise must be made. By considering two opposite application cases, and by determining the key factors, we can present data which would allow content providers to implement their optimal solution.

| Case 1 | Case 2 |
|:---------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------:|
| Transcoding offline: the content is available in every configurations | Transcoding online: the content is transcoded in the right configuration when required by the client |
| Requires more storage | Requires more calculation power |

The key factors which will be measured and used to compare these two cases are the following:

- **CPU load**  
The CPU alone will be handling calculations for managing clients’ requests and transcoding the content. The system load is a measure of the amount of computational work that a computer system performs. More CPU power means higher costs, more generated heat and more electrical power consumed.
- **Storage used**  
The content must be stored and takes a lot of space. Data storage takes a lot of physical space, electrical power and must be maintained regularly.
- **Bandwidth used**  
As content is delivered to the clients via the network, its size may vary depending on its characteristics (resolution, framerate, encoding, etc.) and therefore, the bandwidth used for the streaming process.
- **Quality of Experience**  
The QoE is the measure of the delight or annoyance of a customer's experiences with a service. This is generally a holistic measure which cannot be rationally quantified, however we chose here to focus on two parameters:
  1. Image resolution: The better the streamed resolution, the better the quality of experience.
  2. Buffer length: In streaming applications, the buffer is the locally available content’s data. When the buffer is empty, the client pauses and waits for enough data to be received before resuming (_re-buffering_), which impacts negatively the user experience.

![Edge Computing CDN - Simple Architecture](https://raw.githubusercontent.com/Ressource-Allocation/CDN-Transcode-Sample/master/doc/diagrams/EC-CDN-simple-architecture.png)  
**Figure 2** - General infrastructure

These experiments will be made on the edge node of a minimal edge computing CDN infrastructure composed of one cloud node and one edge node (Figure 2). The first one will contain the entire library though its bandwidth to the clients will be limited, as in real-life applications. The edge node will not be restricted in terms of bandwidth but it will only have the most popular content of the library.

[1]: https://www.statista.com/statistics/271735/internet-traffic-share-by-category-worldwide/