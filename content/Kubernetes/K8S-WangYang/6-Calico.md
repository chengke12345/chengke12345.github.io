# 1. 第三方网络插件

官方提供的插件，解决不了一个问题，<font color="deeppink">「扁平化网络」</font>。第三方网络插件可以有效解决这个问题。现在最主流的第三方方案是 calico, 未来有可能是 cilium。主流的插件都是在 Github 上开源的。

![](Pasted%20image%2020261201191545.png)

Calico 是现在最主流的网络插件。Cilium 提供了可观测性，Pod与Pod 之间的流量提供了可视化信息。cilium 还借助了 eBPF，可扩展的伯克利的数据过滤组件，可以在内核里直接调用程序，性能会更高效。但是，当前它还不够稳定。

第三方插件，主要是在下面几个方面进行对比

![](Pasted%20image%2020261201192830.png)

「网络模型」：Calico 提供的是封装或未封装网络。而其他只提供封装网络。
「路由分发」：能否通过 BGP 协议，将当前每一个 POD 的地址信息，制作成对应的路由表，实现跨节点通信。
「网络策略」：kubernetes 集群中，默认所有 POD 之间的访问都是连通的。如果非要限制 pod A 能访问 pod B，但是 pod B 不能访问 pod A，那就需要网络策略的支持了。
「网格」：不同 kubernetes 集群之间能否进行 service 之间的通信。如果是网格网络，就允许跨 Kubernetes 集群的 service 通信。
「外部数据存储」：进行网络存储的时候，要存一些参数信息，这些参数信息的存放有两个类型，K8S API 和 etcd。etcd 就是存放在 K8S 以外，明显更加灵活。
「加密」：跨节点通信的时候，要保证一定的加密性，防止数据跨节点时被拦截。
「ingress/Egress」: 允许你管理的 kubernetes 和 非kubernetes 的通信路由控制是否能做到。

# 2. 封装网络与非封装网络(Overlay and Underlay)

「underlay network 非封装网络」，是指显示的物理基础层网络设备。underlay 就是数据中心场景的物理设施，保证任何两个点路由可达，其中包含传统的网络技术。<font color="orange">非封装网络也叫「非覆盖网络」</font>

「overlay netowrk」, 一个基于物理网络之上的逻辑网络，虚拟网络。overlay 在网络技术领域是指一种网络架构上叠加的虚拟化技术模式。overlay 网络技术多种多样，一般采用 TRILL, VxLan, GRE, NVGRE 等常用的「隧道技术」，都可以实现封装网络。<font color="orange">封装网络也叫「覆盖网络」</font>

![343](Pasted%20image%2020261201194110.png)![346](Pasted%20image%2020261201195327.png)

左边是非封装网络，右边是封装网络。
# 3. Calico 基本组件

Calico 是一个纯三层的虚拟网络，它没有复用 docker 的 docker0 网桥，而是自己实现的，calico 网络不对数据包进行额外封装，不需要 NAT 和端口映射, 也就是说，它支持 underlay 网络。
Calico 的架构如下：

![](Pasted%20image%2020261202113742.png)

<font color="orange">「Felix」</font>: 主要作用是管理网络接口，编写路由，编写 ACL(Access Control List)，报告当前状态信息。它是真正的网络信息落地的组件。
<font color="orange">「bird」</font>: 不同节点的 bird 连接起来了，它们做的是 BGP 协议的互相收发和同步。非覆盖网络(underlay)，就是通过 BGP 协议，将整个的 pod 的 IP 规划成路由，实现路由跨越。BGP Client 将通过 BGP 协议广播告诉剩余 calico 节点，从而实现网络互通。
<font color="orange">「confd」</font>: 监听 etcd 了解 BGP 配置和全局默认值的更改。confd 根据 etcd 中数据的更新，动态生成 bird 配置文件。当配置文件更改时，confd 触发 bird 重新加载新的。

> [!info] confd 连接 etcd 的两种方式
> confd 组件连通了 etcd，但是这里时虚线，因为当前其他 kubernetes 组件，是不允许直接连接 etcd 的，所以中间一般会加一个 API Server 的服务，通过 API Server 的服务去间接访问 etcd，或者叫存储数据。这里没有把 API Server 加入到架构图里，是因为 calico 有另一种存储方式，就是直接向 etcd 中存储数据(两种方式就是上面的 K8S API 和 etcd). 这里的虚线是说，可以选择 Kubernetes 集群的 API 接口的存储方式，那就是通过 API Server 去连通 etcd，也可以选择直连 etcd的方式。 

Calico 主要就是这三个组件的协同，达到最终网络扁平化的目的。
# 4. VXLAN

Calico 有多种网络类型/网络模式，包括 VXLAN 和 IPIP等。
 


> 上一代的 Flannel，它是在用户空间加了一个 flanneld 的进程，数据报文的封装和解封，需要在用户空间完成。用户空间和内核空间交换数据，是需要拷贝消耗资源的。但如果你的解封和封装都在内核完成的话，它的效率就会足够高，不会发生跟用户空间的数据拷贝关系。

VXLAN 是 Calico 支持的一种网络模式。VXLAN 本身是一种通用的隧道封装协议。Calico 可以利用它在节点之间传输 Pod 流量。Calico 就是利用这种底层技术，去实现扁平化网络。


> [!example] Calico 使用 VXLAN 实现扁平化网络
> containerd 先创建 PodSandBox, 然后按照节点上的 JSON 配置文件调用 Calico 网络插件，执行ADD(加入网络操作)。所以，调用 Calico 的是节点上的 containerd, 容器运行时系统。
> 
> Calico CNI 负责把 Pod 接到本机网络，VXLAN 用在跨节点传输这一步。例如，节点 A 上的 Pod A 向节点 B 上的 Pod B 发包时，如果这段流量启动了VXLAN，节点 A 把原始流量封装进一个 UDP 包。内层目的地址是 Pod B 的 IP，外层目的地址是节点 B 的 IP。底层网络按照外层地址把包送到节点 B，节点 B 解封后再转给 Pod B。

VXLAN 是「基于三层的“二层通信”」。VXLAN 的包是封装在 UDP 的数据包中的，它要求 UDP 在 K8S 节点间的三层可达。两层即 VXLAN
