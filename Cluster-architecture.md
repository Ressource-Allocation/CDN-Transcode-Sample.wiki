The docker cluster being deployed here can be schematized this way.

![Cluster architecture](https://raw.githubusercontent.com/Ressource-Allocation/CDN-Transcode-Sample/master/doc/diagrams/cluster-architecture.png)<br/>
**Figure 2** - Diagram of the cluster

## Services details

### Redis service

### Zookeeper service

### Kafka service

### CDN service

### VoD service

This is the transcoding server

### Live service

## Docker PS of a running cluster

| IMAGE | REPOSITORY | NAMES |
|----------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| wurstmeister/kafka |  | k8s_kafka-service_kafka-service-6cdb58b9ff-hq87h_default_5650f1cd-da10-4059-94a6-1e62a35fbc0a_1 |
| redis |  | k8s_redis-service_redis-service-5bd66d7c69-x5mxt_default_662d3622-c82f-46b0-85f0-dc2f72906755_0 |
| zookeeper |  | k8s_zookeeper-service_zookeeper-service-5c49ddd64c-4jrnv_default_91e7bd4e-14a7-42fd-9db2-42a7fecc781b_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_redis-service-5bd66d7c69-x5mxt_default_662d3622-c82f-46b0-85f0-dc2f72906755_0 |
| f9376525a08a | ovc_cdn_service | k8s_cdn-service_cdn-service-7c9f6fcb4b-z2vvc_default_07647979-9b15-4e9b-81bc-8eb768479d13_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_zookeeper-service-5c49ddd64c-4jrnv_default_91e7bd4e-14a7-42fd-9db2-42a7fecc781b_0 |
| c80a60537141 | ovc_software_transcode_service | k8s_vod0-service_vod0-service-856777d865-8n584_default_25b9f570-928e-4f4e-a4ed-8ce1e571fa54_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_cdn-service-7c9f6fcb4b-z2vvc_default_07647979-9b15-4e9b-81bc-8eb768479d13_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_kafka-service-6cdb58b9ff-hq87h_default_5650f1cd-da10-4059-94a6-1e62a35fbc0a_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_vod0-service-856777d865-8n584_default_25b9f570-928e-4f4e-a4ed-8ce1e571fa54_0 |
| eb516548c180 | k8s.gcr.io/coredns | k8s_coredns_coredns-5c98db65d4-nrjd6_kube-system_e02c573c-c9c2-421e-8849-b4caadf2e474_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_coredns-5c98db65d4-nrjd6_kube-system_e02c573c-c9c2-421e-8849-b4caadf2e474_1 |
| eb516548c180 | k8s.gcr.io/coredns | k8s_coredns_coredns-5c98db65d4-ptxkm_kube-system_da63d562-60ee-4969-ac66-ed7114a35be2_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_coredns-5c98db65d4-ptxkm_kube-system_da63d562-60ee-4969-ac66-ed7114a35be2_0 |
| ff281650a721 | quay.io/coreos/flannel | k8s_kube-flannel_kube-flannel-ds-amd64-lm2hw_kube-system_089dbd15-f7db-4a71-96c5-3fb05eef5406_0 |
| 232b5c793146 | k8s.gcr.io/kube-proxy | k8s_kube-proxy_kube-proxy-8qq4d_kube-system_d6a66cb4-2d63-4d5c-921d-c5110b2d6149_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-flannel-ds-amd64-lm2hw_kube-system_089dbd15-f7db-4a71-96c5-3fb05eef5406_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-proxy-8qq4d_kube-system_d6a66cb4-2d63-4d5c-921d-c5110b2d6149_0 |
| 5eb2d3fc7a44 | k8s.gcr.io/kube-apiserver | k8s_kube-apiserver_kube-apiserver-ubuntu-cassiopee_kube-system_0336e441b69626f95f884c43c0f6d0a8_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-apiserver-ubuntu-cassiopee_kube-system_0336e441b69626f95f884c43c0f6d0a8_0 |
| e77c31de5547 | k8s.gcr.io/kube-controller-manager | k8s_kube-controller-manager_kube-controller-manager-ubuntu-cassiopee_kube-system_44f6b9cce90e81a472520a3fb9751d10_0 |
| 703f9c69a5d5 | k8s.gcr.io/kube-scheduler | k8s_kube-scheduler_kube-scheduler-ubuntu-cassiopee_kube-system_7d5d3c0a6786e517a8973fa06754cb75_0 |
| 2c4adeb21b4f | k8s.gcr.io/etcd | k8s_etcd_etcd-ubuntu-cassiopee_kube-system_fe722ef260ba0b7b4f5f3a1367f43cb9_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-scheduler-ubuntu-cassiopee_kube-system_7d5d3c0a6786e517a8973fa06754cb75_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_kube-controller-manager-ubuntu-cassiopee_kube-system_44f6b9cce90e81a472520a3fb9751d10_0 |
| k8s.gcr.io/pause:3.1 |  | k8s_POD_etcd-ubuntu-cassiopee_kube-system_fe722ef260ba0b7b4f5f3a1367f43cb9_0 |

_- WIP - Created on April 25, 2020_