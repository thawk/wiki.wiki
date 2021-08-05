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
    - RoCE(RDMA over Converged Ethernet)
      - RoCE v1: ethertype ``0x8915``
      - RoCE v2: UDP port ``4791``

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

* **SQ**: Send Queue

* **RQ**: Receive Queue

* **CQ**: Completion Queue
  - A CQ can be associated with more than one QP

* **SRQ**: (Shared Receive Queue)
  - A queue which holds WQEs for incoming messages from any RC/UC/UD QP which is associated with it.
  - More than one QPs can be associated with one SRQ

* **WR**: Work Request
  - a data structure that describes a piece of work to be completed:
    - a message to be sent
    - a message to be received
  - An application posts a WR to a queue.

* **RWR**: Receive Work Request

* **SWR**: Send Work Requests

* **WC**: Work Completion

* **WQE** (pronounced wookie): Work Queue Element
  - Once posted to a work queue, a WR becomes an element of that queue, called a WQE

* **CQE** (pronounced cookie): Completion Queue Element

* **HCA** (Host Channel Adapter)

* **AH** (Address Handle)
  - An object which describes the path to the remote side used in UD QP

* **VA** (Virtual Address)

* **L-KEY**
  - The L_KEY is used when the app accesses the memory

* **R-KEY**
  - The R-KEY is passed to a responder during RDMA READ or WRITE operations

* **Q-KEY**
  – (RD, UD only). Since datagrams are unconnected, Q-Keys are used to govern access to a remote QP.
  - Normally, this access would be governed by comparing the SLID/DLID against QP context.

* **ULP** (Upper Layer Protocol)

* **OFED**

* **RC** (Reliable Connection)
  * 1:1
  * 可靠送达
  * 按序投递
  * 类似``TCP``

* **UC** (Unreliable Connection)
  * 1:1
  * 不保证送达，有可能丢失

* **UD** (Unreliable Datagram)
  * 用一个QP收发任意其他UD QP的数据
  * 不保证送达，有可能丢失
  * 不保证顺序
  * 支持多播（1:N)
  * 类似``UDP``

* **GRH** (Global Routing Header)

* **PD** (Protection Domain)
  - Object whose components can interact with only each other. These components can be AH, QP, MR, MW and SRQ.
  - A protection domain is used to associate Queue Pairs with Memory Regions and Memory Windows, as a means for enabling and controlling network adapter access to Host System memory.
  - PDs are also used to associate Unreliable Datagram queue pairs with Address Handles, as a means of controlling access to UD destinations.
  - ``struct ibv_pd`` is used to implement protection domains.

* **MW** (Memory Window)

* **MR** (Memory Registration)
  - The registration process pins the memory pages (to prevent the pages from being swapped out and to keep physical <-> virtual mapping).
  - During the registration, the OS checks the permissions of the registered block.
  - The registration process writes the virtual to physical address table to the network adapter.
  - When registering memory, permissions are set for the region. Permissions are local write, remote read, remote write, atomic, and bind.

* **CM** (Communication Manager)
  - An entity responsible to establish, maintain, and release communication for RC and UC QP service types
  - The Service ID Resolution Protocol enables users of UD service to locate QPs supporting their desired service.
  - There is a CM in every IB port of the end nodes

#### 要点

* 顺序
  - Ordering is guaranteed for all WRs submitted to a given send queue
  - Ordering is guaranteed to all WRs submitted to a given receive queue
  - There are no ordering guarantees between send and receive queues
  - There are no ordering guarantees between QPs

  - 表现有序: WRs submitted to a single SQ must be initiated, sent and completed in the order they are submitted
  - 实现并行: However, processing of the data transfers from multiple WRs submitted to the same SQ can be done in parallel – in particular, data may be placed into target memory in any order
  - For an RDMA_WRITE, the contents of the target buffer are indeterminate until a subsequent Send message is completed by consuming a WC at the target (e.g., an ACK is sent back and completes at the target)

* RDMA操作
  - channel semantic
    - Send/Receive
    - 必须先建立连接
    - 双方都不需要知道对端内存地址
    - Send/Receive一一匹配
    - 必须先Receive，再Send
    - RWR肯定有WC，SWR的WC是可选的
  - memory semantic
    - RDMA Read/RDMA Write
    - 由发起方执行所有操作
    - 被动方不用执行任何操作
      - 在开始传输前，需要告诉发起方其虚拟内存位置及rkey
    - 被动方没有任何反馈
      - 不占用CPU
      - 没有事件、没有完成通知
    - 发起方需要知道被动方的虚拟内存位置
    - 需要额外通过Send/Receive传输内存位置、rkey，并在传输完成后通知被动方

* RDMA目标
  – High Bandwidth Utilization
  – Low Latency
  – Low CPU utilization

* RDMA主要功能
  * Zero-copy data transfers
    - Data moves directly from user memory on one side to user memory on the other side
    - No CPU intervention
    - No intermediate buffering
  * Kernel by-pass
    - User has direct access to the Channel Adapter
    - No kernel-level protocol handling
    - All protocol handling done on the Channel Adapter

* Client-Server Model
  * Server
    * Listener
      * Waits for connections from clients
    * Agent
      * Transfers data with one client
  * Client
    * Connects to a server's listener
    * Transfers data with a server's agent

## 典型应用架构

1. Get the device list;
   * Every device in this list contains both a name and a GUID.
   * For example the device names can be: mthca0, mlx4_1.

2. Open the requested device;
   * Iterate over the device list, choose a device according to its GUID or name and open it.

3. Query the device capabilities;

4. Allocate a Protection Domain to contain your resources;

5. Register a memory region;
   * VPI only works with registered memory.
   * Any memory buffer which is valid in the process’s virtual space can be registered.

6. Create a Completion Queue (CQ);
   * A CQ contains completed work requests (WR).
   * Each WR will generate a completion queue entry (CQE) that is placed on the CQ.
   * The CQE will specify if the WR was completed successfully or not.

7. Create a Queue Pair (QP);
   * Creating a QP will also create an associated send queue and receive queue.

8. Bring up a QP;
   * A created QP still cannot be used until it is transitioned through several states, eventually getting to Ready To Send (RTS).

9. Post work requests and poll for completion;
   * Use the created QP for communication operations.

10. Cleanup;
    - Destroy objects in the reverse order you created them:
      - Delete QP
      - Delete CQ
      - Deregister MR
      - Deallocate PD
      - Close device

## 参考资料

远程资料：

* [服务器总线结构图](https://blog.csdn.net/lm236236/article/details/100626522)
* [网卡型号说明](https://www.mellanox.com/files/doc-2020/pb-connectx-5-vpi-card.pdf)
* [RDMA的简介](https://cloud.tencent.com/developer/article/1420687)
* [RHEL7的配置](https://access.redhat.com/documentation/zh-cn/red_hat_enterprise_linux/7/html/networking_guide/ch-configure_infiniband_and_rdma_networks)
* [h3c关于RDMA的介绍](https://www.h3c.com/cn/Service/Document_Software/Document_Center/Home/Switches/00-Public/Trending/White_Paper/RDMA_Tech_White_Paper-6W100/)
* [无损网络和PFC](https://blog.csdn.net/bandaoyu/article/details/115346857)
* [RDMA 在数据中心的可靠传输](https://zhuanlan.zhihu.com/p/257228128)

* [Minimizing the Hidden Cost of RDMA](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.189.1285&rep=rep1&type=pdf)

网站：

* [OFED](https://www.openfabrics.org/)

