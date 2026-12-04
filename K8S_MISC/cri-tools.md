# cri-tools 工具介绍
----

**`cri-tools`** 是 Kubernetes SIG 官方维护的一组针对 **CRI（Container Runtime Interface，容器运行时接口）** 的命令行调试与合规性测试工具集。

自 Kubernetes 移除了 `dockershim` 后，生产节点上通常直接运行 `containerd` 或 `CRI-O`，而 `cri-tools` 就是排查节点上 Pod、容器和镜像问题的核心工具（类似于早期的 `docker ps`、`docker logs`）。   

## `cri-tools` 核心工具

- **`crictl`（最常用）**：面向 CRI 兼容容器运行时的命令行客户端，用于在 Kubernetes 节点上直接查看和调试 Sandbox（Pod）、容器与镜像状态。   
  - 常见子命令：`crictl pods`、`crictl ps`、`crictl images`、`crictl logs`、`crictl exec`、`crictl inspect`、`crictl stats`。
  - 配置文件默认路径通常为 `/etc/crictl.yaml`（可指定 `runtime-endpoint` 和 `image-endpoint`）。
- **`critest`**：用于验证容器运行时实现是否符合 Kubernetes CRI 规范的基准测试工具，主要供容器运行时开发者或集群构建者在集成测试时使用。

> **注意**：`cri-tools` 定位是**节点级排障与调试**，并不用于日常手动编排和管理业务生命周期——通过 `crictl` 在节点上创建的 Pod 或容器，可能会因为不在 `kubelet` 的期望状态中而被 `kubelet` 自动清理。   

## 与 K8S集群版本的对应关系

`cri-tools` 的版本号直接对齐 Kubernetes 的发版节奏，核心原则如下：   

1. **次版本号（Minor Version）保持一致**：官方推荐 `cri-tools` 的次版本号（`1.x`）与 Kubernetes 集群的次版本号**相同**，因为 Kubernetes 每个次版本新增或调整的 CRI 字段/特性，需要同版本的 `crictl` 才能完整识别与展示。
   - 例如：K8s `1.32.x` 集群，优先搭配 `cri-tools` `1.32.x`。
2. **修订号（Patch Version）不必强求完全一致**：`cri-tools` 的修订号（`1.x.z`）与 K8s 的 patch 版本并非严格同步发布。同一 `1.x` 次版本下，通常使用该分支最新的 patch 版本即可。   
3. **跨版本兼容性与 CRI API 版本**：
   - 在同一大/次版本附近，相邻小版本通常具备良好的向后/向前兼容能力，但跨多个次版本时，可能出现新字段无法解析或旧字段已废弃的情况。
   - 从协议层看，Kubernetes 自 `v1.26` 起仅支持 CRI `v1` API；使用较新的 `crictl` 连接较老的 CRI 运行时时，也可能受限于运行时侧支持的 CRI API 版本。   

| **维度**              | **对应建议 / 说明**                                          |
| --------------------- | ------------------------------------------------------------ |
| **次版本号（`1.x`）** | 尽量与 K8s 集群次版本号保持一致                              |
| **修订号（`1.x.z`）** | 无需与 K8s 的 patch 号一一对应，选同分支较新版本即可         |
| **节点范围**          | 按需安装在需要登机排障的 Worker / Control Plane 节点（如 `/usr/local/bin`） |


# cri-tools的可替代性

在新版本的 Kubernetes 集群中，**没有完全等价替代 `crictl` 做 K8s CRI 层排障的 `containerd` 原生工具**。

`containerd` 生态里确实有两个常见命令行工具——**`ctr`** 和 **`nerdctl`**——但它们的定位和能力与 `crictl` 有明显差异，只能算“部分替代”或“补充”，而不是直接替换。   


## 类似 `crictl` 的工具

`crictl` 走的是 Kubernetes 的 **CRI（Container Runtime Interface）** 协议，能直接理解 K8s 的 **Pod / Sandbox** 视角以及 K8s 层的容器/镜像元数据；

而 `ctr` 和 `nerdctl` 直接对接 `containerd` 自身的 API 与命名空间（K8s 默认命名空间是 `k8s.io`）。   

| 维度                   | `crictl`（K8s CRI 工具）                          | `ctr`（containerd 自带底层 CLI）                    | `nerdctl`（containerd 生态 Docker 风格 CLI） |
| ---------------------- | ------------------------------------------------- | --------------------------------------------------- | -------------------------------------------- |
| **是否随包自带**       | 需安装 `cri-tools`                                | 随 `containerd` 自带                                | 需单独安装（非 `containerd` 核心二进制自带） |
| **Pod / Sandbox 视角** | 原生支持（`pods`、`inspectp` 等）                 | 无原生 Pod 概念（需通过容器/任务视角看）            | 支持部分 K8s 命名空间查看（如 `-n k8s.io`）  |
| **日常排障体验**       | 贴合 K8s 节点排障（`logs`、`exec`、`ps`、`pods`） | 偏底层调试，参数繁琐，缺少 `logs`/`exec` 等便捷封装 | 体验接近 `docker`，适合镜像查看/拉取等操作   |
| **通用性**             | 适用于所有 CRI 运行时（`containerd`、`CRI-O` 等） | 仅限 `containerd`                                   | 仅限 `containerd`                            |

## 两个工具在 K8s 新版本中的实际作用

1. **`ctr`（`containerd` 自带底层工具）**
   - **适合场景**：`crictl` 没装、CRI 服务异常或需要直接排查 `containerd` 守护进程/任务底层状态时的兜底手段。
   - **注意**：操作 K8s 资源时通常要显式指定命名空间 `-n k8s.io`（例如 `ctr -n k8s.io containers ls`、`ctr -n k8s.io images ls`）。在节点上直接用 `ctr` 创建/修改容器或任务，容易与 `kubelet` 的预期状态冲突，排障时尽量以“只读查看”为主。
2. **`nerdctl`（Docker 风格客户端）**   
   - **适合场景**：习惯了 `docker` 命令的人，想在节点上查看或拉取 `-n k8s.io` 命名空间下的镜像、容器时使用（例如 `nerdctl -n k8s.io images`、`nerdctl -n k8s.io ps -a`）。   
   - **局限**：它不是 `containerd` 官方核心组件自带工具，生产节点未必预装；且在 K8s Pod 排障上，依然不如 `crictl` 直观完整。   

## 新版本 K8s 下的实用建议

- **首选仍是 `crictl`**：在较新的 K8s 集群中排查节点级 Pod/容器问题，`crictl` 依然是最顺手、最不容易误解 K8s 语义的工具。   

- **临时没装 `crictl` 时**：先用 `ctr -n k8s.io ...` 做快速只读核查（确认 `containerd` 是否存活、镜像或容器是否存在），或者在集群层面优先使用 `kubectl logs` / `kubectl debug` / `kubectl describe`。   

  

# cri-tools 源码构建

## 准备工作
----

构建 `cri-tools` 需要在构建机上准备以下基础环境：

- **Go 语言环境**：建议安装与目标 `cri-tools` 分支 `go.mod` 要求匹配的 Go 版本（较新版本通常需要较新的 Go 1.22+ / 1.23+）。
- **基础构建工具**：`git`、`make` 以及常见编译工具链（如 `gcc` 等）。   
- **网络访问**：首次编译需要拉取 Go 模块依赖（若处于内网环境，可提前在有网机器下载依赖或直接传输编译好的二进制文件）。



## 构建流程
---

### **1.检查 Go 与基础工具：**Prerequisite。

确认构建机已安装 `git`、`make` 和 `go`，且 Go 版本满足要求。

```bash
git --version && make --version && go version
```

*Verification:* 命令均正常输出版本号，且 `go version` 符合仓库 `go.mod` 中的版本要求。

## **2.克隆源码并切换到对应版本 Tag：**

拉取 `kubernetes-sigs/cri-tools` 仓库，并检出与你 Kubernetes 集群次版本匹配的 release tag（例如 `v1.32.0` 或更具体的 tag）。

```bash
git clone https://github.com/kubernetes-sigs/cri-tools.git
cd cri-tools
git checkout v1.32.0
```

*Verification:* 执行 `git status` 和 `git describe --tags` 显示已处于预期的版本 tag，且工作区干净。

## **3.编译二进制文件：**。

在仓库根目录执行 `make` 构建 `crictl` 和 `critest`（如需要测试相关工具，可按需执行 `make install.tools`）。

```bash
make
```

*Verification:* 构建过程无报错退出，且生成的可执行二进制文件（如 `_output/crictl` 或对应输出路径，以实际 `make` 输出为准）可正常执行 `./_output/crictl --version`。

**4.安装到系统 PATH 并验证：**。

执行 `make install` 将二进制安装到默认目录（通常为 `/usr/local/bin`），随后测试连接容器运行时。

```bash
sudo make install
crictl version
```

*Verification:* `which crictl` 指向 `/usr/local/bin/crictl`，且 `crictl version` 能够输出客户端版本以及运行时信息（若提示 socket 权限或路径问题，需配置 `/etc/crictl.yaml` 或使用 `sudo`）。

## 常见问题

### 常见排障与补充提示

- **拉取依赖慢或失败**：国内网络环境下可配置 Go 代理，例如 `go env -w GOPROXY=[https://goproxy.cn](https://goproxy.cn),direct`。
- **不想在生产节点装编译环境**：推荐在一台干净的同架构构建机（如 `linux/amd64` 或 `linux/arm64`）上完成编译，只把 `crictl` 二进制复制到目标 K8s 节点的 `/usr/local/bin/` 下即可。
- **首次运行报错找不到 socket**：检查 `containerd` 或 `CRI-O` 的 CRI 监听地址（常见为 `unix:///run/containerd/containerd.sock`），并在 `/etc/crictl.yaml` 中配置 `runtime-endpoint` 与 `image-endpoint`。   
