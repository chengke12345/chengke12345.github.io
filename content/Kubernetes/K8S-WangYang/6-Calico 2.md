# 1. 第三方网络插件

官方提供的插件，解决的是容器在网络中的初始化问题，但是官方插件解决不了一个问题，<font color="deeppink">「扁平化网络」</font>。第三方网络插件可以有效解决这个问题。现在最主流的第三方方案是 calico, 未来有可能是 cilium。主流的插件都是在 Github 上开源的。

![](Pasted%20image%2020261201191545.png)

Calico 是现在最主流的网络插件。Cilium 提供了可观测性，Pod与Pod 之间的流量提供了可视化信息。cilium 还借助了 eBPF，<font color="orange">「可扩展的伯克利的数据过滤组件」</font>，<font color="#eb4e">可以在内核里直接调用内核执行对应的程序，这样性能会更高效</font>。但是，当前它还不够稳定。

第三方插件，主要是在下面几个方面进行对比

![](Pasted%20image%2020261201192830.png)

「网络模型」：Calico 提供的是封装或未封装网络。而其他只提供封装网络。
「路由分发」：能否通过 BGP 协议，将当前每一个 POD 的地址信息，制作成对应的路由表，实现跨节点通信。

> [!tip] BGP 
> BGP(Border Gateway Protocal) 是一种外部网关协议，用于在互联网上交换路由和可达性信息。BGP 可以帮助进行跨集群 pod 之间的网络。路由分发功能对于非封装的 CNI 插件是必须的。如果想构建跨网段拆分的集群，路由分发是一个很好的功能。

「网络策略」：kubernetes 集群中，默认所有 POD 之间的访问都是连通的。如果非要限制 pod A 能访问 pod B，但是 pod B 不能访问 pod A，那就需要网络策略的支持了。
「网格」：不同 kubernetes 集群之间能否进行 service 之间的通信。如果是网格网络，就允许跨 Kubernetes 集群的 service 通信。(这里 service 就理解为 Pod)
「外部数据存储」：进行网络连通的时候，即 CNI 插件执行的时候，要存一些参数信息，这些参数信息存放处有两个类型，K8S API 和 etcd。etcd 就是存放在 K8S 以外，明显更加灵活。
「加密」：跨节点通信的时候，要保证一定的加密性，防止数据跨节点时被拦截。
「ingress/Egress」: 允许你管理的 kubernetes 和 非kubernetes 的通信路由控制是否能做到。

# 2. 封装网络与非封装网络(Overlay and Underlay)

「underlay network 非封装网络」，是指现实的物理基础层网络设备。underlay 就是数据中心场景的物理设施，保证任何两个点路由可达，其中包含传统的网络技术。<font color="orange">非封装网络也叫「非覆盖网络」</font>

「overlay netowrk」, 一个基于物理网络之上的逻辑网络，虚拟网络。overlay 在网络技术领域是指一种网络架构上叠加的虚拟化技术模式。overlay 网络技术多种多样，一般采用 TRILL, VxLan, GRE, NVGRE 等常用的「隧道技术」，都可以实现封装网络。<font color="orange">封装网络也叫「覆盖网络」</font>

![343](Pasted%20image%2020261201194110.png)![346](Pasted%20image%2020261201195327.png)

左边是非封装网络，右边是封装网络。

> [!info] underlay 非封装网络
> 在左边的非封装网络里，有两个工作节点。第一个节点两个容器 10.42.0.2 和 10.42.0.3 都连接到网桥 docker0 上。然后有一个 BGP 路由信息，通过 ETCD 将两边的路由表进行学习公开。
> 如果左边节点的 10.42.0.2 想要访问右边节点的 10.42.1.2，只需要把数据报文发给 docker0, 然后 docker0 去查询路由表，就可以通过一步一步的路由方案，经过物理网络，到达目标容器或 Pod。整个过程中，<font color="orange">数据报文并没有被封装</font>。


> [!info] overlay 封装网络
> 从左边节点的 10.42.0.2 想要访问右边节点的 10.42.1.2。docker0 网桥连接的是 flanneld(flannel CNI 插件)，flannel 是典型的封装网络。当容器发送数据的时候，flanneld 会在外面加一层数据报文，具体要看使用的封装虚拟网络是 VXLAN 还是 IPIP 模式。flanneld 封装后，发送给对方的 flanneld. 然后，对方的 flanneld 拆包发送目标容器或 pod。 

重点是看当前的数据报文，在传递到目标容器内的时候，有没有在外面嵌套一层新的包体。
# 3. Calico 基本组件

Calico 是一个纯三层的虚拟网络，<font color="#eb4e">它没有复用 docker 的 docker0 网桥，而是自己实现的</font>。
Calico 网络可以不对数据包进行额外封装，不需要 NAT 和端口映射, 也就是说，它支持 underlay 网络。Calico 功能性非常全面，支持覆盖网络和非覆盖网络，<font color="orange">有三种工作类型</font>。这三种类型，有的要对数据包做额外封装，有的可以不封装。但是，<font color="#eb4e">使用封装网络是行业采用的一种通用技术</font>。

Calico 的架构如下：

![](Pasted%20image%2020261202113742.png)

<font color="orange">「Felix」</font>: 主要作用是管理网络接口，编写路由，编写 ACL(Access Control List)，报告当前状态信息。它是真正的网络信息落地的组件。
<font color="orange">「bird」</font>: 不同节点的 bird 连接起来，进行 BGP 协议的互相收发和同步。非覆盖网络(underlay)，就是通过 BGP 协议，将整个的 pod 的 IP 规划成路由，实现路由跨越。BGP Client 将通过 BGP 协议广播告诉剩余 calico 节点，从而实现网络互通。
<font color="orange">「confd」</font>: 通过监听 etcd 了解 BGP 配置和全局默认值的更改。confd 根据 etcd 中数据的更新，动态生成 bird 配置文件。当配置文件更改时，confd 触发 bird 重新加载新的。

> [!info] confd 连接 etcd 的两种方式
> confd 组件连通了 etcd，但是这里时虚线，因为当前其他 kubernetes 组件，是不允许直接连接 etcd 的，所以中间一般会加一个 API Server 的服务，通过 API Server 的服务去间接访问 etcd，或者叫存储数据。这里没有把 API Server 加入到架构图里，是因为 calico 有另一种存储方式，就是直接向 etcd 中存储数据(两种方式就是上面的 K8S API 和 etcd). 这里的虚线是说，可以选择 Kubernetes 集群的 API 接口的存储方式，那就是通过 API Server 去连通 etcd，也可以选择直连 etcd的方式。 

Calico 主要就是这三个组件的协同，达到最终网络扁平化的目的。

# 4. Calico 的网络工作模式

Calico 的网络工作模式有三个,「VXLAN」,「IPIP」,「BGP」。
这三个网络工作模式的详细讨论参考 [VXLAN · IPIP · BGP](7-VXLAN%20·%20IPIP%20·%20BGP.md)

简单说
- VXLAN 模式借助虚拟网络技术，实现「三层可达的二层网络」。这种网络模式在只要三层可达的网络中，就可以建立关联。
- IPIP 模式，通过 Linux 内核和 IPIP 隧道工作方式实现的封包，它可以跨 IPv4, IPv6 网络。
- BGP 模式不需要封包，性能更加理想，但是跨多个局域网，要经过路由器的话，需要对节点和路由器进行一些较为复杂的网络配置，打通整个 BGP 网络才可以。

VXLAN 和 IPIP 模式需要封包与解包，性能相对较弱。BGP 的性能很强，但是配置更加复杂。



