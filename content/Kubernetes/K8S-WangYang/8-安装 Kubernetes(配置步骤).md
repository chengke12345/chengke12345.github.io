安装 Kubernetes 是在 RockyLinux 环境配置之后，配置一个小型集群，「一主两从外加一个路由器的架构」。下面详细说明。
# 1. kubernetes 两种集群安装方式

目前安装 kubernetes 的方式大致分为两种：第一种是基于 kubeadm 或在 kubeadm 之上开发的自动化工具，对 kubernetes 集群进行安装和初始化。第二种是「二进制方式安装」。它们之间最大的区别就是 kubernetes 整个集群所有组件以什么方式运行。kubeadm 是把所有组件通过「容器化的方式运行」。二进制安装，是把组件变成「系统进程」的方式运行。
容器进程是一种「特殊的系统进程」，它需要被名字空间隔离。二进制的安装方式，是使用纯系统进程的方式运行组件。

二进制方式的优点就是能够更灵活的安装出集群，缺点是晦涩难以理解。现在最主流的安装方式还是 kubeadm。
kubeadm 是 kubernetes 官方开发的一个简化安装 kubernetes 的流程工具。它会把所有组件都通过容器化的方案引导起来。这样就带来了一些优势
- <font color="orange">「简单」</font>使用起来足够简单。各个不同系统组件的进程，不需要我们管，一条命令就能初始化。
- <font color="orange">「自愈」</font>如果组件容器出现损坏或错误，直接杀死这个容器就好了，再启动一个新的替换它。能这样做的原因是当前容器启动代价很低, 因为代价很低，所以我们可以直接放弃它启动一个新的.
缺点就是这种方式有很多自动化过程，掩盖了很多细节，一般人很难理解它是如何启动起来的。

# 2.  搭建 kubernetes 集群架构

我们搭建一个 kubernetes 集群，采用「一主两从」的架构

![](Pasted%20image%2020261213162745.png)

首先，需要一个路由器 Router, 使用 ikuai 实现的「软路由」。一个 Mater 节点，两个 Node 节点，有的地方也把 Node 叫做 Worker。Master 和 Node 节点上都安装 RockLinux, 三个节点分别叫做 RL-1, RL-2, RL-3。并且节点上都配置一张网卡，RL-1(Master) 网卡的 IP 地址是 192.168.66.11, RL-2(Node) 网卡的 IP 地址是 192.168.66.12, RL-3(Node)网卡的 IP 地址是 102.168.66.13。三个主机节点接入网络的方式都是 Host-Only，即这个网络不对外，是内部私有局域网。路由器 R 一张网卡以 Host-Only 接入局域网，另一张网卡以 NAT 方式接入，让内网的机器要访问外网只能通过路由器作为网关对外访问。三个节点和路由器, 相当于共同连接在一个交换机上。

# 3. 初始化配置

然后有一些配置要求需要注意
「Master 主节点」：主机器的 CPU 要大于两个核心，这是官方规定，因为 master 节点上要运行大量组件，<font color="orange">如果低于两核心，系统不允许初始化</font>。我们这里设置为 4 核心。主节点的内存最好在 4GB 以上。 NIC(Network Interface Card)只要有 1 块就可以。磁盘设置为 100 GB。
`CPU >= 2Core, MEM >= 4GB, NIC >=1, DISK = 100GB`

「Node 节点」: Node 是真正运行容器的角色机器。它跟集群承载的任务量直接划等号。所以尽量把资源都给它。这里给出一个下限
`CPU >= 1, MEM >= 2GB, NIC >= 1, DISK = 100GB`

>最终确定的硬件条件是，4GB 内存，4核 CPU, 100GB 磁盘，两张网卡，一张 Host-Only, 一张NAT 模式。 

<font color="deeppink">初始化配置，参考</font>[RockyLinux环境配置](Kubernetes/K8S-WangYang/4-RockyLinux环境配置)<font color="deeppink">下面的配置步骤是接着RockyLinux环境配置往下的</font>
# 4. 路由器(软路由)配置

首先我们到 ikuai 官网上下载软路由的 ISO。在 ikuai 官网上的下载，我们可以看到

![432](Pasted%20image%2020261220125924.png)

ISO 有两个版本，一个是 32 位，一个是 64 位。在当前实验环境中，我们使用 32 位，因为它就是用 1GB 内部，节约了资源。64 位需要 4GB 内存。<font color="orange">但是，在生产环境中一定选择 64 位的</font>。

然后我们新建一个vmware 虚拟机。新建虚拟机时，选择「自定义(高级)」--> 「硬件兼容性(默认)」--> 「稍后安装操作系统」--> 选择客户操作系统要选择两个其他

![315](Pasted%20image%2020261220130738.png)

这里版本的选择，会导致创建的虚拟机使用的虚拟硬件不一样，如果不这样选择，32 位的 ikuai 路由器软件可能识别不了很多复杂硬件。

然后核心选择一个即可，内存拉到 1GB。然后这台虚拟机作为路由器要配置两张网卡，第一张网卡选择 Host-Only，第二张网卡后面我们添加为 NAT。SCSI 控制器选择默认 BusLogic 就可以。磁盘类型一定选择 IDE，因为 32 位的 ikuai 不认识其他磁盘格式。然后默认创建新的磁盘，默认 8GB 就可以。完成以后。我们在虚拟机设置中添加第二张网卡，默认 NAT，提供伪真的公网网络，我们要通过这个网卡访问互联网。然后将 CD/DVD 中设置成我们下载的 ISO 镜像。

然后进入系统开始安装

![540](Pasted%20image%2020261220133908.png)

选择 1，安装完成后自动重启。听见蜂鸣声，进入系统。然后我们需要对路由器配置 IP 

![545](Pasted%20image%2020261220134132.png)

![546](Pasted%20image%2020261220134308.png)

这里面有一个「设置 LAN/WAN 地址，选择它，然后选择「设置 LAN1 地址」。这里给了示例，先写 IP，再写子网掩码 255.255.255.0。这里我们就设置成 192.168.66.200/255.255.255.0。

然后按 q 退出，再按 q 锁定控制台，然后可以看到路由器 IP 就设置成功了。

![550](Pasted%20image%2020261220134951.png)

注意⚠️：我们这里设置的是 LAN1，意思就是这张网卡是连接内部网络的，内部机器连接到这个网卡地址和路由器通信。

然后我们可以通过浏览器进入路由器的web管理页面设置 WAN。访问 http://192.168.66.200:80.
![416](Pasted%20image%2020261220135518.png)

默认用户名密码都是 admin。然后我们进入到管理页面，这是一个纯软件的路由器

![](Pasted%20image%2020261220140025.png)

可以看到 lan1 是通的，但是 wan1 没通，因此另一张网卡 eth1 也是空闲的。然后点击「网络设置」--> 「内外网设置」
![100](Pasted%20image%2020261220140249.png) ![562](Pasted%20image%2020261220140354.png)

然后对 wan1 这个外网的网口，绑定到 eth1 这个网卡上。点击绑定后，默认的接入方式就是 DHCP。设置完成之后，保存。这样路由器就可以给当前这几台机器，提供外网访问能力。
总结一下路由器的配置过程：

> [!attention] 路由器配置过程
> 安装完了 ikuai 软路由后。首先配置 LAN，这是 Host-Only 内部局域网访问路由器的地址，所以这是 LAN 网口。只要设置它为内部网络的网段里一个空闲 IP 即可。然后设置 WAN，绑定到 NAT 网卡上，内部节点都是通过这个虚拟网卡访问外部互联网的。LAN 和 WAN 分别对应 Host-Only 和 NAT 网卡。路由器就完成设置了。

# 5. 节点网络配置

三台虚拟机，一台是 192.168.66.11, 第二台是 192.168.66.12，第三台是192.168.66.13。11 作为 master, 12 和 13 作为 node 或者 worker。

它们之间的网络架构在上面已经说明。这里讨论一下具体配置。对于三个节点，以 RL-1 为例，其他两个完全一样。

<font color="deeppink">注意⚠️: 以下节点的配置，每个节点都要做。</font>
### IP, 网关, dns 地址配置 和 NAT网卡关闭

RL-1 中配置了两张网卡，一张网卡是 Host-Only 接入私有内部局域网，一张网卡是 NAT 模式。两张网卡分别对应两个网卡配置文件。

```bash
/etc/NetworkManager/system-connections/ens160.nmconnection
/etc/NetworkManager/system-connections/ens192.nmconnection
```

我们需要修改 ens160, 它对应于 Host-Only 内部网络，然后暂时先把 ens192 默认不启动，因为 它是 NAT 模式。

><font color="orange">为了避免在网络初始化的时候，可能造成寻址机器的时候，找错了网段，发生错误，我们设置在启动时候，默认不启动这个网卡，在后续需要的时候再启动它，这是为了防止一些不必要的错误。</font>

通过 `vi /etc/NetworkManager/system-connections/ens160.nmconnection` 配置 ens160 网卡

![](Pasted%20image%2020261220123859.png)

首先把 RL-1 的 IP 配置成 192.168.66.11, 然后用逗号分隔，后面接网关地址，这里是 192.168.66.200(后面会配置路由器的 Host-Only 网卡的地址)。然后配置 dns 为 114.114.114.114 然后再用分号间隔，提供 Google 的 dns 作为备用 8.8.8.8。

然后`vi /etc/NetworkManager/system-connections/ens160.nmconnection` 配置 ens192 网卡

![](Pasted%20image%2020261220124733.png)

这里主要是把「自动连接关闭 `autoconnect=false`」。

<font color="deeppink">注意⚠️:RL-1，RL-2， RL-3 的 ens160, ens192 网卡，我们做同样设置</font>。
### Swap 分区关闭

<font color="deeppink">注意⚠️: swap 分区关闭，对每个节点都要做。</font>

如果我们的机器本身初始化出来就是为了安装 kubernetes 集群的，那么分区的时候就没必要分 Swap 分区。如果已经分区了，我们可以把它关闭。

使用 `swapoff -a` 代表临时关闭 swap 分区，重启以后就会恢复，所以这个命令不是永久生效的。要关闭 swap 分区是因为 kubernetes  在初始化的时候，会检测当前 swap 分区有没有关闭，因为交换分区会影响软件运行的效率，现在技术已经很成熟了，内存也便宜了，为什么还要交换分区呢？所以，我们默认关闭 swap，除非没有虚拟内存确实无法运行软件。

我们对节点设置永久关闭，永久关闭的逻辑，就是把分区挂载命令注释掉，因此修改 `/etc/fstab`
```bash
sed -i 's:/dev/mapper/rl-swap:#/dev/mapper/rl-swap:g' /etc/fstab
```

RL-1，RL-2，RL-3 三台主机都做同样的操作。
### 修改主机名

我们要对当前的 Linux 机器修改主机名，因为 kubeadm 在装 kubernetes 集群的时候，会把当前的主机名抓取为节点名称。默认是 localhost, 但是每个节点都叫这个名字就会有问题。
设置 RL-1 节点: `hostnamectl set-hostname k8s-master-01`
设置 RL-2 节点: `hostnamectl set-hostname k8s-node-01`
设置 RL-3 节点: `hostnamectl set-hostname k8s-node-02`
注意⚠️，RL-1，RL-2，RL-3 都是虚拟机的名字，它们是在 vmware 软件中识别虚拟机的名字。不是 Linux 的主机名。

然后我们在 `/etc/hosts` 中去添加信息，让机器认识这些主机，添加：
```bash
# vim /etc/hosts, 在里面添加 
192.168.66.11 k8s-master01 m1
192.168.66.12 k8s-node01 n1
192.168.66.13 k8s-node02 n2
```

即 192.168.66.11 的主机名叫 k8s-master01, 简称 m1。12, 13 以此类推。

<font color="deeppink">每个节点各自完成主机名修改</font>
### 安装 ipvsadm

```bash
yum install -y ipvsadm
```

<font color="deeppink">每个节点都要安装。</font>
### epel 源，bridge-utils 网桥工具<font color="orange">【RockyLinux环境配置里面已经做过】</font>

<font color="deeppink">每个节点都要做如下安装。</font>

然后开启每一个节点的路由转发
```bash
echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf
sysctl -p
```

然后安装 epel 源和网桥工具 bridge-utils, 它可以帮助我们做一些网络调试。

```bash
yum install -y epel-release
yum install -y bridge-utils
```

### 加载 br_netfilter 模块<font color="orange">【RockyLinux环境配置里面已经做过】</font>

所有经过网桥的流量，都必须要经过防火墙的处理。我们需要把这个模块放在开机自启的加载文件中。并且开启 IPv4 下的所有网桥流量被防火墙回调的模块，以及 IPv6下的防火墙回调的选项。这是 docker 会使用到的设置。

```bash
modprobe br_netfilter
echo `br_netfilter` >> /etc/modules-load.d/bridge.conf
echo `net.bridge.bridge-nf-call-iptables=1` >> /etc/sysctl.conf
echo `net.bridge.bridge-nf-call-ip6tables=1` >> /etc/sysctl.conf
sysctl -p
```

这一步每个节点都要做。
## 6. 安装 Docker <font color="orange">【RockyLinux环境配置里面已经做过】</font>
添加 docker-ce yum 源。中科大的仓库 ustc

```bash
sudo dnf config-manager --add-repo https://mirrors.ustc.edu.cn/docker-ce/linux/centos/docker-ce.repo #添加 yum 源

cd /etc/yum.repos.d # 切换中科大源
sed -e `s|download.docker.com|mirrors.ustc.edu.cn/docker-ce|g` docker-ce.repo > docker-ce-ustc.repo
mv docker-ce.repo docker-ce.epo.back #原来的repo做备份

yum -y install docker-ce
```

首先，添加 yum 源，config-manager 会在给定的中科大网站上，下载 docker-ce.repo 仓库配置文件，放在 /etc/yum.repos.d/ 中。但是这只是下载 repo 文件本身，repo 文件中的内容，仍然指向docker 官方的地址。我们需要替换它为中科大的镜像地址，利用 sed 修改文件将结果重定向到 docker-ce-ustc.repo 中，将原来的 docker-ce.repo 做备份成 docker-ce.repo.back，以后如果中科大的源失效了，可以备切回官方下载源。

### 添加 docker 配置信息<font color="orange">【RockyLinux环境配置里面已经做过】</font>

```bash
cat > /etc/docker/daemon.json << EOF
{
	"data-root": "/data/docker",
	"exec-opts": ["native.cgroupdriver=systemd"],
	"log-driver": "json-file",
	"log-opts": {
		"max-size": "100m",
		"max-file": "100"
	},
	"insecure-registries": ["harbor.xinxainghf.com"],
	"registry-mirrors": ["https://docker.m.daocloud.io", "https://kfp63jaj.mirror.aliyuncs.com"]
}
EOF
mkdir -p /etc/systemd/system/docker.service.d

systemctl daemon-reload && systemctl restart docker && systemctl enable docker
```

“data-root” 指定当前的数据目录在哪里。exec-opts 指定 cgroup 的驱动为 systemd, 这是官方建议的。log-driver, 当前日志以 json 文件方式保存。log-opts 指定当前最大文件大小和最大文件数量。然后添加一个地址，这是后面使用的 harbor, 以及配置一个 docker 镜像的代理站。
然后创建  docker 的启动目录，也就是配置文件的目录。

<font color="deeppink">注意⚠️，以上的安装每个节点都要操作</font>。

# 7. 安装 CRI-docker 

<font color="deeppink">注意⚠️， CRI-docker 也是需要每个节点都要安装的。</font>
kubernetes 架构下的节点管理方式如下：

![526](Pasted%20image%2020261221114411.png)

master 节点上会运行 API Server(AS) 组件，它会把调度创建 pod，并把新建信息产生出来。各个节点上的 kubelet 会监听 AS，看一下自己是否需要创建 pod 和容器。如果需要创建，kubelet 不会自己创建容器，它会调用 Docker 或 podman 实际创建。容器种类很多，Docker 和 podman 并不使用 "同一种语言"(比如 docker 讲英文,podman 讲中文)。kubelet 无法用一种语言调用各种容器。

docker 使用的语言是 OCRI(Open Container Runtime Interface), 而 podman 使用的是 CRI(Container Runtime Interace), 这是两套完全不同的接口。
使用 CRI 接口的有 Podman, Containerd, RKT 等，并且越来越多。如果 kubelet 只使用 OCRI，那就只有 docker 能响应，如果使用 CRI，那 docker 就不能响应。docker 使用量太大，而 CRI 接口越来约广泛，kubernetes 就采用了一个方案，dockershim, 可以理解为它是一个“垫片”，负责把 CRI 的调用翻译成 OCRI，这样就可以用 CRI 调用 docker。

![539](Pasted%20image%2020261221121015.png)

之前说 kubernetes 要抛弃 docker，它抛弃的不是 docker，而是 dockershim 这个"垫片"。这个功能现在被 docker 官方自己维护起来了。这个被 docker 自己维护起来的项目就是 「CRI-docekr」。

所以，现在我们需要安装 CRI-docker
<font color="deeppink">以下操作，每个节点都要做。</font>

```bash 
wget https://github.com/Mirantis/cri-dockerd/releases/download/v0.3.9/cri-dockerd-0.3.9.amd64.tgz
tar -zxvf cri-dockerd-0.3.9.amd64.tgz
cp cri-dockerd/cri-dockerd /usr/bin/
chmod a+x /usr/bin/cri-dockerd
```

> 基本步骤：
> - ① 第一步下载。
> - ② 第二步解包。
> - ③ 第三步将包内的 cri-docker 的可执行文件放在 /usr/bin 下
> - ④ 然后加上可执行权限。
> - ⑤ 接着编写对应的服务管理脚本
> - ⑥ 最后创建一个套接字文件即可。

第五步，编写的 CRI-docker 服务管理脚本如下：

![](Pasted%20image%2020261221122955.png)

文本如下
```bash
cat <<"EOF" > /usr/lib/systemd/system/cri-docker.service
[Unit]
Description=CRI Interface for Docker Application Container Engine
Documentation=https://docs.mirantis.com
After=network-online.target firewalld.service docker.service
Wants=network-online.target
Requires=cri-docker.socket
[Service]
Type=notify
ExecStart=/usr/bin/cri-dockerd --network-plugin=cni --pod-infra-container-image=registry.aliyuncs.com/google_containers/pause:3.8
ExecReload=/bin/kill -s HUP $MAINPID
TimeoutSec=0
RestartSec=2
Restart=always
StartLimitBurst=3
StartLimitInterval=60s
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity
TasksMax=infinity
Delegate=yes
KillMode=process
[Install]
WantedBy=multi-user.target
EOF
```

比较重要的是中间的启动命令 ExecStart, 首先指定可执行程序 /usr/bin/cri-dockerd. 当前传递的是基于 cni 实现的网络插件。然后 pod 的初始化容器，即 pause 容器，用的是 google 提供的 3.8 版本。这里使用阿里云的国内 yum 源提供的。

第六步，我们要创建一个套接字的生成脚本

![](Pasted%20image%2020261221123142.png)
文本如下：

```bash
cat <<"EOF" > /usr/lib/systemd/system/cri-docker.socket
[Unit]
Description=CRI Docker Socket for the API
PartOf=cri-docker.service
[Socket]
ListenStream=%t/cri-dockerd.sock
SocketMode=0660
SocketUser=root
SocketGroup=docker
[Install]
WantedBy=sockets.target
EOF

systemctl daemon-reload
systemctl enable cri-docker
systemctl start cri-docker
systemctl is-active cri-docker
```

然后再去 daemon reload, 设置开机自启，启动 cri-docker, 然后再看一下它的存活状态。

这样 Docker 准备好了，CRI-docker 也准备好了，已经准备好了为 kubernetes 提供服务了，接下来，就需要安装 kubeadm, kubectl, kubelet 了。

<font color="deeppink">注意⚠️：上面的操作每台机器都需要执行</font>。
# 8. 安装 kubeadm

添加 kubeadm 的 yum 源

<font color="deeppink">以下操作，在每个节点上分别执行</font>

```bash
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF
```

然后安装 <font color="orange">「kubelet」</font>,<font color="orange">「 kubectl」</font>, <font color="orange">「kubeadm」</font>这三个工具

```bash
yum install -y kubelet-1.29.0 kubectl-1.29.0 kubeadm-1.29.0 --disableexcludes=kubernetes # 脚本中有 excludes 过滤，执行时要把 excludes 过滤关掉

systemctl enable kubelet.service
```

然后把 kubelet 服务设置为开机自启。 注意⚠️，这里是设置为开机自启，不是 restart, 因为配置文件还没有准备好，直接启动会报错。<font color="deeppink">每个节点都需要开机自启</font>。

> [!tip]  三个工具：「kubelet」「 kubectl」「kubeadm」
> kubectl 是命令行管理工具。kubeadm 初始化集群工具。而 kubelet 需要以系统进程的方式运行，上面的 `system enable kublet.service` 就是设置它开机自启以系统进程运行。


> [!attention] kubelet 要以系统进程的方式运行
> 启动流程大致为: Linux 先启动，然后是 docker,  接着是 cri-docker，然后是要启动一些 kubernetes 组件，比如 api server, etcd 等。
> 但是 kubernetes 组件无法通过 docker 保证它能正常启动并进入工作状态。所以启动 kubernetes 组件的任务，交给 kubelet 来执行。我们要先启动 kubelet，由 kubelet 去保证 kubernetes 组件能正常启动，包括 AS(API Server)/ CM(Controller Manager)/ SCH(Scheduler) 等。这就是为了 kubelet 要以系统进程的方式安装，并且设置成开机自启`system enable kublet.service` ，因为它是把 kubernetes 引导起来的关键。

<font color="deeppink">以上操作，在每个节点上分别执行。</font>
# 9. 初始化 kubernetes 集群

kubelet, kubectl, kubeadm 三个工具安装完成后，我们就可以初始化 kubernetes 集群节点了。

### 首先初始化主节点 master

```bash
kubeadm init --apiserver-advertise-address=192.168.66.11 --image-repository registry.aliyuncs.com/google_containers --kubernetes-version 1.29.0 --service-cidr=10.10.0.0/12 --pod-network-cidr=10.244.0.0/16 --ignore-preflight-errors=all --cri-socket unix:///var/run/cri-dockerd.sock
```

kubeadm init 初始化，首先指定当前主服务器, 即 master 地址是 192.168.66.11。
然后指定镜像仓库，也就是到哪里下载组件所需的容器镜像，如果不指定会默认指向 GCR，Google 的镜像仓库中。
然后指定当前 kubernetes 的版本 1.29.0。指定 service 资源的 cidr 网络的范围， pod 的 cidr 网络的范围。跳过前置的错误检测。
指定 CRI 的套接字的位置。如果以 docker 配合 CRI-docker 实现 CRI 接口，那这条命令必须指定。不然会找不到套接字。

然后我们执行上面的命令，对 master 节点进行初始化。
<font color="deeppink">注意⚠️: 这是初始化 kubernetes 集群的 master 节点，所以上面的命令只在 master 节点上执行。</font>

在执行完成后，输出了一些信息：

![](Pasted%20image%2020261223003236.png)

它要求，如果要使用集群，就要在自己的 `$HOME` 目录下创建一个 `.kube` 目录。然后拷贝 `/etc/kubernetes/admin.conf` 到 `$HOME/.kube/config`。 这个 config 文件就是 master 连接到集群的钥匙。然后赋予权限。

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $Home/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

这个操作是让 master 充当管理员角色，具有管理员权限，能够连接到集群的各个节点。管理员管理信息和集群信息，就在 config 里。
<font color="deeppink">注意⚠️：这个操作只在主节点 master 上进行就可以了</font>。

执行完之后就可以通过 kubectl get node 读取当前的节点信息名，kubectl 会默认到 `$HOME/.kube/config` 下读取配置文件，连接节点读取信息。目前就只有 master01 一个节点，处于Not Ready 状态

![](Pasted%20image%2020261221180851.png)

### Node / Worker 节点加入集群 

然后另外两个节点 node01 和 node02 要加入集群，在master节点启动成功后就能看到

![](Pasted%20image%2020261221181154.png)

在 n1 和 n2 节点要加入集群，就需要执行下面红框中的命令，在master节点启动后，这里已经给出了提示。注意⚠️，在 n1 和 n2 上执行时直接复制这里的 token 和 hash。但是这个命令是 --cri-socket unix:///var/run/cri-dockerd.sock 这个套接字产生的，所以必须把它加上：

![](Pasted%20image%2020261221181820.png)

```bash
kubeadm join 192.168.66.11:6443 --token xx.xxx \ # token 必须是 master 给的 token
--discovery-token-ca-cert-hash sha256:xxxx \ # hash 也必须是 master 给出的 hash
--cri-socket unix:///var/run/cri-dockered.sock # 必须把套接字文件加上
```

对 n1 和 n2 执行这个命令后，这两个节点就加入了集群.

![](Pasted%20image%2020261223005606.png)

再用 kubectl get node, 三个节点都加入集群了。目前状态都是未就绪 Not Ready

![](Pasted%20image%2020261221182131.png)

它们只是接入了集群，但是节点并不是正在运行状态。
# 10. 部署网络插件

kubernetes 要正常工作，所有容器或 pod 必须工作在一个扁平的网络空间中。所以接下来要部署网络差价。calico 公网提供的 calico 网络插件了安装步骤的说明文件。

[https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises#install-calico-with-kubernetes-api-datastore-more-than-50-nodes](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises#install-calico-with-kubernetes-api-datastore-more-than-50-nodes)

大致的部署步骤为：

```
安装 Docker
↓
安装 cri-dockerd
↓
安装 kubeadm、kubelet、kubectl
↓
初始化 Kubernetes 集群
↓
安装 Calico 网络插件  ← 当前步骤
↓
节点进入 Ready 状态
```

<font color="deeppink">注意⚠️：这部分操作，只在 master 节点上执行</font>

### 修改配置文件

首先我们把 calico 的网络部署配置文件下载下来

```bash
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.3/manifests/calico-typha.yaml -o calico.yaml
```

我们把它命名为 calico.yaml。然后我们需要对这个配置文件修改。一个是需要指定 pod 的 IP 网段或者范围，一个是需要将默认 IPIP 的网络模式关闭，这里我们使用吞吐率更高的 BGP 模式。

```bash
# vi calico.yaml

CALICO_IPV4POOL_CIDR 指定的 Pod 网段

#修改为 BGP 模式
-name: CALICO_IPV4POOL_IPIP
 value: "Always" #改为 Off
#calico.yaml 文件太长，可以通过 vi 的查找功能找到上面两项。
```

![324](Pasted%20image%2020261223044709.png) ![367](Pasted%20image%2020261223044727.png)


另外，注意⚠️ 这里的很容易出现 calico-kubelet-controller 的探针超时问题。所以还要把 calico.yaml 中的探针超时改为更长的 10s。
在 vi 中查询 `/image:.*kube-controllers`, 然后从当前位置，再查找 `/readinessProbe`, 在下面添加 `timeoutSeconds: 10`

![](Pasted%20image%2020261223133803.png)

### 在集群上应用配置文件

修改完配置文件后，我们就可以执行： 

```bash
kubectl -apply -f calico.yaml # 原名为 calico-typha.yaml
```

它执行的操作就是，把部署文件 calico-typha.yaml(重命名为了calico.yaml) 的内容，应用在当前集群上。

<font color="deeppink">注意⚠️：`kubelet -apply -f calico.yaml` 只在 master 节点上运行</font>。
但是 master 节点和 node 节点会根据配置的需求，各自拉取需要的镜像。并且在各个节点上都启动一个  calico-node 的 pod。之所以会有这样的操作，是因为在 calico.yaml 配置文件中，定义了一个 DaemonSet

```YAML
kind: DaemonSet
apiVersion: apps/v1
metadata:
name: calico-node
namespace: kube-system
```

DaemonSet 会保证每个符合条件的节点上都运行一个对应的 calico-node 的 pod。
所以，整个执行架构，可以表示为：

```text
Masterkubectl apply -f calico.yaml
          │
          ▼
Kubernetes API Server
          │
          ▼
DaemonSet Controller
          │
┌─────────┼─────────┬─────────┐
▼         ▼         ▼         ▼
Master    Node01    Node02    Node03
│         │         │         │
自动拉取   自动拉取   自动拉取   自动拉取
│         │         │         │
calico-node calico-node calico-node calico-node
```

每个节点都会拉取的镜像是 4 个：
```bash
docker.io/calico/node:v3.26.3
docker.io/calico/cni:v3.26.3
docker.io/calico/kube-controllers:v3.26.3
docker.io/calico/typha:v3.26.3
```

注意⚠️：国内很可能无法访问 Docker 的官方镜像仓库，可能需要配置可用的镜像仓库。我们配置了 https://docker.m.daocloud.io

执行完了配置文件之后我们可以通过下面命令查看 pod，正常情况下，状态应该全是 Running。

```bash
kubectl get pod -A # 查看所有 Pod
kubectl get pods -n kube-system -o wide | grep calico # 只查看 calico 相关的 pod 
```

然后，可以使用 `kubectl get nodes` 查看节点状态，此时，节点应该是 READY 状态了。是因为我们把 calico.yaml 文件应用到集群上，完成了网络初始化设置。

![](Pasted%20image%2020261223162937.png)

<font color="deeppink">注意⚠️：以上操作只在 master 节点上执行</font>。

可以看到 三个节点的状态都是 Ready 了，并且 master01 的 ROLES 是 control-plane，控制台。然后当前所有的 pods 都是 READY 并且正在 Running.

到这里，kubernetes 集群就部署成功了。以上就是 kubernetes 集群部署初始化的完整流程。

# 10. 安装输出信息分析

在初始化集群，初始化 master 的时候

```bash
kubeadm init --apiserver-advertise-address=192.168.66.11 --image-repository registry.aliyuncs.com/google_containers --kubernetes-version 1.29.0 --service-cidr=10.10.0.0/12 --pod-network-cidr=10.244.0.0/16 --ignore-preflight-errors=all --cri-socket unix:///var/run/cri-dockerd.sock
```

我们看到的输出信息是：
> 注意⚠️：这是另外的执行环境，旨在说明输出信息的含义，不是上面环境产生的输出。

![](Pasted%20image%2020261223164236.png)

首先 `[init]` 告诉我们使用的 kubernetes 的版本是 v1.29.2。然后开始进行一些前置检测 `Running pre-flight checks`。然后，为当前的 kubernetes 集群下载镜像 `Pulling images required for setting up a Kubernetes cluster`。然后给给我们提供了一个小命令 `You can also perform this action in beforehand using 'kubeadm config images pull'` 通过这个小命令 `kubeadm config images pull` 可以把当前集群所用的镜像提前下载好。

然后告诉我们 CRI sandbox 镜像使用的是我们指定的 aliyuncs上的 3.8 版本，要不指定的话，它就会从 Google 的 GCR 上去找，国内可能连不上。 

然后告诉我们使用了一个目录 `/etc/kubernetes/pki`, 里面放的是证书。

![](Pasted%20image%2020261223165542.png)


> [!attention] HTTP / HTTPS 协议
> 因为当前所有 kubernetes 集群的组件之间的连通，都是基于 HTTPS 协议实现的。一般 HTTP /  HTTPS 协议通常都是 B/S 架构，但是现在很多环境都在使用 HTTP 和 HTTPS 协议去实现 C/S 架构。原理很简单，不管是 B/S 还是 C/S 架构下，本质上都是节点之间要传递数据信息，HTTP 协议可以上传，可以下载，可以修改，可以更新，可以删除，HTTP 协议实际上已经是一个非常成熟的数据传输协议了，所以现在我们接触的大型项目，几乎都在采用 HTTP 或 HTTPS 做 CS 架构开发。这种方式，不会有任何问题。
> 
> HTTPS 相对于 HTTP 而言的好处，就是它支持加密。所以 kubernetes 中全部采用 HTTPS 协议做加密组件之间的数据传递。所以需要上面列举的这么多证书。

再往下看

![](Pasted%20image%2020261223224517.png)

`Generatin "ca" certificate and key` 就是生成一些 CA 证书和 key。包括后面 DNS 的域名和 IP(10.0.0.1, 192.168.66.11)。
接下来就是针对不同组件，比如 `apiserver-kubelet-client` 客户端, 包括代理端 `front-proxy-client` 代理端, 包括 etcd 等等一系列的 CA 证书创建。

然后又应用了一个 kubeconfig 目录，在 `/etc/kubernetes 下

![](Pasted%20image%2020261223225449.png)

`Writing...` 生成了一堆 kubeconfig 文件。 

![](Pasted%20image%2020261223225718.png)

可以看到有 `admin.conf` 文件, 在初始化 master 的时候，我们把这个文件拷贝到了 `$HOME/.kube/config` 文件进行了重命名。这个文件是连接集群的钥匙。谁拿到这个 admin.conf  文件，谁就是管理员，可以连接到当前集群里。所以，这个文件要好好保存。

还有 `controller-manager.conf`, `kubelet.conf`, `scheduler.conf`, `super-admin.conf` , 这几个都是对应不同组件的授权文件，相当于它们各自的钥匙，绑定了对应权限。

再往下看

![](Pasted%20image%2020261223230718.png)

它将以静态 pod 的方案，从 `/etc/kubernetes/manifests` 这个目录启动一些 Pod 或就叫 静态 Pod。这个目录中存放的是一些清单文件。 

![](Pasted%20image%2020261223231126.png)

有 `etcd.yaml`, `kube-apiserver.yaml`, `kube-contorller-manager.yaml`, `kube-scheduler.yaml`。这几个组件一起启动，就组成了 kubernetes 集群的 master 端。

上面题到整个 kubernetes 的启动流程是

```bash
Linux --> docker --> cri-docker --> kubelet --> AS(apiserver)/CM(Controller Manager)/SCH(Scheduler)
```

所以 `/etc/kubernetes/manifests` 这个目录的作用是，kubelet 在启动以后，就会检索 manifests 下有没有对应的 yaml 文件， 并且把这些 yaml 文件启动为对应的组件。这些组件启动完成以后，就形成了 kubernetes 集群。这就是开机自启的奥秘。(其中这些 yaml 文件中的内容，就是封装了一些容器启动的命令)

基于目录下的这些清单文件，就启动了对应的静态 Pod：

![](Pasted%20image%2020261223232902.png)

并且写了一个 kubelet 的环境变量，`放在了 /var/lib/kubelet/kubeadm-flags.env`。

![](Pasted%20image%2020261223233432.png)

然后告诉我们等待控制器端 control plane 从 /etc/kubernetes/manifest 这个目录去静态启动 Pod。耗时预计 4 分钟，实际上只用了 7 秒就完成了。
再往后，就是创建 ConfigMap  `kubeadm-config`配置文件，存储 kubeadm 的配置参数。再往后就是创建 kubelet 的配置文件 ConfigMap`kubelet-config` 。

再往后，就是进行 RBAC 的赋予权限。

![](Pasted%20image%2020261224034126.png)

再往后就是对应添加一些插件，比如这里 CoreDNS, 它可以给集群内部提供域名解析能力。kube-proxy，它可以帮我们监听 apiserver 将当前防火墙规则和负载均衡规则在本节点落地。

![](Pasted%20image%2020261224034426.png)

然后再往后，就是告诉我们控制器端已经初始化完成了，`Your Kubernetes control-plane has initialized successfully`。

![](Pasted%20image%2020261224034923.png)

然后是之前已经完成的设置 `.kube` 目录，可以供 kubectl 读取访问整个集群。
然后，它让我们要部署一个 pod 网络给集群使用, 然后给了一个文件地址，是官方对几个常见网络插件， CNI 插件做了一个简单描述。