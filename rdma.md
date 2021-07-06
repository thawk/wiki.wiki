## OFA培训材料

### part1-OFA_Training_Sept_2016.pdf

#### 术语

* **RDMA**: **R**emote **D**irect **M**emory **A**ccess
  - application-to-application communication
  - Remote: communication at a distance
  - Direct: does not require a ‘higher authority’ for each access
  - Memory: virtual-to-virtual transfers...even across a network

* **Verbs**
  - An API used by an application to control and conduct an RDMA operation.

* **Channel Adapter** (**CA**)
  - An I/O device that allows an application to conduct RDMA operations directly
  - 由硬件好软件共同组成
  - 分3种类型
    - iWARP
    - InfiniBand
    - RoCE

* **Requester**
  - initiates and controls an RDMA operation
  - A request flows from the requester to the responder
  - A requester may request a READ or a WRITE operation
  - A WRITE operation transfers data from the requester to the responder
  - A READ operation transfers data from the responder to the requester

* **Responder**
  - responds to requests

* **Channel Interface**
  - 应用与Channel Adapter之间的薄层
  - 运行于user space

* **I/O**
  - 通常有3类：存储、网络和IPC
  - 通常都需要操作系统介入

* **Channel I/O**
  - An I/O channel is a conduit between applications
  - The OS establishes the channel, thus a channel is isolated and protected
  - But the OS is not itself part of the channel!
  > Channel I/O allows applications to communicate very efficiently

* **QP**: Queue Pair
  - QP = send queue + receive queue
  - An application can create many QPs
  - Each QP is associated with exactly one application

* **CQ**: Completion Queue
  - A CQ can be associated with more than one QP

* **WR**: Work Request
  - a data structure that describes a piece of work to be completed: 
    - a message to be sent
    - a message to be received
  - An application posts a WR to a queue. 

* **WQE** (pronounced wookie): Work Queue Element
  - Once posted to a work queue, a WR becomes an element of that queue, called a WQE

* **CQE** (pronounced cookie): Completion Queue Element

#### 要点

* 顺序
  - Ordering is guaranteed for all WRs submitted to a given send queue
  - Ordering is guaranteed to all WRs submitted to a given receive queue
  - There are no ordering guarantees between send and receive queues
  - There are no ordering guarantees between QPs

* RDMA操作
  - channel semantic
    - Send/Receive
  - memory semantic
    - RDMA Read/RDMA Write

## 参考资料

远程资料：

* [服务器总线结构图](https://blog.csdn.net/lm236236/article/details/100626522)
* [网卡型号说明](https://www.mellanox.com/files/doc-2020/pb-connectx-5-vpi-card.pdf)
* [RDMA的简介](https://cloud.tencent.com/developer/article/1420687)
* [RHEL7的配置](https://access.redhat.com/documentation/zh-cn/red_hat_enterprise_linux/7/html/networking_guide/ch-configure_infiniband_and_rdma_networks)
* [h3c关于RDMA的介绍](https://www.h3c.com/cn/Service/Document_Software/Document_Center/Home/Switches/00-Public/Trending/White_Paper/RDMA_Tech_White_Paper-6W100/)
* [无损网络和PFC](https://blog.csdn.net/bandaoyu/article/details/115346857)
* [RDMA 在数据中心的可靠传输](https://zhuanlan.zhihu.com/p/257228128)

网站：

* [OFED](https://www.openfabrics.org/)

