# Kubernetes 组件版本

> 查询时间:2026-09-18
> 查询目标:192.168.10.21、192.168.10.22、192.168.10.23
> 集群架构:Loongnix(龙芯),镜像仓库 `cr.loongnix.cn`

---

## 一、组件版本汇总

三台主机同属一个 K8s 集群,组件版本完全一致。

| 组件                     | 版本     | 来源 / 镜像                                                 |
| ------------------------ | -------- | ----------------------------------------------------------- |
| kubeadm                  | v1.29.0  | 主机二进制                                                  |
| kubelet                  | v1.29.0  | 主机二进制                                                  |
| kubectl (client)         | v1.29.0  | 主机二进制                                                  |
| kube-apiserver (server)  | v1.29.0  | `cr.loongnix.cn/kubernetes/kube-apiserver:v1.29.0`          |
| kube-controller-manager  | v1.29.0  | `cr.loongnix.cn/kubernetes/kube-controller-manager:v1.29.0` |
| kube-scheduler           | v1.29.0  | `cr.loongnix.cn/kubernetes/kube-scheduler:v1.29.0`          |
| kube-proxy               | v1.29.0  | `cr.loongnix.cn/kubernetes/kube-proxy:v1.29.0`              |
| etcd                     | 3.5.10-0 | `cr.loongnix.cn/kubernetes/etcd:3.5.10-0`                   |
| coredns                  | v1.11.1  | `cr.loongnix.cn/kubernetes/coredns:v1.11.1`                 |
| containerd               | v1.7.0.m | 主机二进制                                                  |
| Kustomize (kubectl 内置) | v5.0.4   | kubectl 内嵌                                                |

---

## 二、集群拓扑

| 节点 IP       | 角色   | Hostname   | 运行组件                                                     |
| ------------- | ------ | ---------- | ------------------------------------------------------------ |
| 192.168.10.21 | Master | k8s-master | etcd、kube-apiserver、kube-controller-manager、kube-scheduler、kubelet、kube-proxy、coredns |
| 192.168.10.22 | Worker | —          | kubelet、kube-proxy                                          |
| 192.168.10.23 | Worker | —          | kubelet、kube-proxy                                          |

---

## 三、kube-system Pod 清单(集群级)

| Pod 名称                           | 状态    | 镜像                                                        |
| ---------------------------------- | ------- | ----------------------------------------------------------- |
| etcd-k8s-master                    | Running | `cr.loongnix.cn/kubernetes/etcd:3.5.10-0`                   |
| kube-apiserver-k8s-master          | Running | `cr.loongnix.cn/kubernetes/kube-apiserver:v1.29.0`          |
| kube-controller-manager-k8s-master | Running | `cr.loongnix.cn/kubernetes/kube-controller-manager:v1.29.0` |
| kube-scheduler-k8s-master          | Running | `cr.loongnix.cn/kubernetes/kube-scheduler:v1.29.0`          |
| kube-proxy-4799l                   | Running | `cr.loongnix.cn/kubernetes/kube-proxy:v1.29.0`              |
| kube-proxy-dqwqn                   | Running | `cr.loongnix.cn/kubernetes/kube-proxy:v1.29.0`              |
| kube-proxy-jqt5n                   | Running | `cr.loongnix.cn/kubernetes/kube-proxy:v1.29.0`              |
| coredns-7fc6567dd7-nzrjq           | Running | `cr.loongnix.cn/kubernetes/coredns:v1.11.1`                 |
| coredns-7fc6567dd7-wpqc2           | Running | `cr.loongnix.cn/kubernetes/coredns:v1.11.1`                 |

---

## 四、各节点原始查询结果

### 192.168.10.21(Master)

```text
--- kubectl ---
Client Version: v1.29.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version:  v1.29.0
--- kubelet ---
Kubernetes v1.29.0
--- kubeadm ---
v1.29.0
--- containerd ---
containerd github.com/containerd/containerd v1.7.0.m
  Go version: go1.25.11
```

### 192.168.10.22(Worker)

```text
--- kubectl ---
Client Version: v1.29.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version:  v1.29.0
--- kubelet ---
Kubernetes v1.29.0
--- kubeadm ---
v1.29.0
--- containerd ---
containerd github.com/containerd/containerd v1.7.0.m
  Go version: go1.15.6
```

### 192.168.10.23(Worker)

```text
--- kubectl ---
Client Version: v1.29.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version:  v1.29.0
--- kubelet ---
Kubernetes v1.29.0
--- kubeadm ---
v1.29.0
--- containerd ---
containerd github.com/containerd/containerd v1.7.0.m
  Go version: go1.15.6
```

---

## 五、结论

- 集群为标准 **Kubernetes v1.29.0 + etcd 3.5.10 + containerd 1.7.0** 组合。
- 三节点组件版本一致,kube-system 下所有 Pod 均为 `Running` 状态,集群运行正常。
- 控制面组件以静态 Pod(容器)方式运行,主机上无独立二进制,版本以容器镜像 tag 为准。
- 镜像统一来自 Loongnix 龙芯镜像仓库 `cr.loongnix.cn/kubernetes`。
