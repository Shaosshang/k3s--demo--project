# K3s 轻量 Kubernetes 单节点集群部署实践

> 学习练手项目：在 VirtualBox + Ubuntu 虚拟机中从零搭建 K3s 单节点集群，部署 Nginx 服务，记录完整操作步骤、常用命令与一次真实故障排查过程。

## 一、项目简介

本项目记录从零搭建轻量 Kubernetes（K3s）单节点集群的全过程，涵盖环境准备、集群安装、权限配置、应用部署、故障排查与环境备份，可作为 Kubernetes 入门学习与面试项目素材。

| 项目     | 内容                             |
| ------ | ------------------------------ |
| 运行环境   | VirtualBox 虚拟机 + Ubuntu Server |
| 集群发行版  | K3s（Rancher 出品的轻量 Kubernetes）  |
| 部署应用   | Nginx（`nginx:alpine` 轻量镜像）     |
| 服务暴露方式 | NodePort                       |
| 当前状态   | 集群搭建完成；Nginx 因网络问题待稳定网络后复测     |

## 二、目录结构

```
.
├── README.md              # 项目说明文档（本文件）
├── nginx-deploy.yaml      # Nginx 的 Deployment + Service 资源清单
└── notes/
    └── troubleshooting.md # 故障排查详细记录
```

## 三、环境与前置准备

### 1. 虚拟机与系统

- 在 VirtualBox 中新建虚拟机，分配内存与磁盘，安装 Ubuntu Server；
- 确认虚拟机可以正常联网。

### 2. 系统前置配置（K8s 硬性要求）

- **关闭 swap 交换分区**：开启 swap 时，内存不足会把数据换到磁盘，调度器无法准确判断节点内存、Pod 性能不稳定，因此 Kubernetes 官方要求关闭。
- **配置内核参数 / 加载必要内核模块**，满足容器运行时要求。

## 四、集群搭建步骤

### 1. 安装 K3s（国内镜像脚本）

使用国内镜像源脚本一键安装单节点 K3s：

```bash
curl -sfL https://rancher-mirror.rancher.cn/k3s/k3s-install.sh | INSTALL_K3S_MIRROR=cn sh -
```

- 解释：`curl -sfL` 下载国内镜像站的安装脚本；`INSTALL_K3S_MIRROR=cn` 指定使用国内镜像，加速组件下载；`sh -` 把下载到的脚本交给 shell 执行，将 K3s 作为系统服务安装，开机自动重启。

> 说明：若想核对自己当时实际敲过的命令，可在虚拟机执行 `history | grep k3s` 查看命令历史，以历史记录为准。

### 2. 配置 kubectl 访问权限

K3s 默认配置文件位于 `/etc/rancher/k3s/k3s.yaml`，只有 root 可读。复制到普通用户目录并修改属主后，即可不用 `sudo` 直接使用 `kubectl`：

```bash
mkdir -p ~/.kube
```

- 解释：在当前用户家目录下创建 `.kube` 配置目录，`-p` 表示目录已存在时也不报错。

```bash
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
```

- 解释：把 K3s 的集群配置文件复制到用户配置目录，作为 kubectl 读取的配置。

```bash
sudo chown $(id -u):$(id -g) ~/.kube/config
```

- 解释：把配置文件属主改为当前普通用户，避免普通用户读取配置时权限不足。

### 3. 验证集群状态

```bash
kubectl get nodes
```

- 解释：查看集群节点列表；确认节点状态为 `Ready`，即集群部署成功、可用。

## 五、部署 Nginx 应用

### 方式一：命令行快速创建（本次实操采用）

```bash
kubectl create deployment nginx-demo --image=nginx:alpine
```

- 解释：创建名为 `nginx-demo` 的 Deployment，使用 `nginx:alpine` 镜像启动容器；Deployment 负责管理 Pod，保证指定副本数量持续运行，Pod 异常时自动重建（自愈）。

```bash
kubectl expose deployment nginx-demo --type=NodePort --port=80
```

- 解释：为 `nginx-demo` 创建 Service，类型为 NodePort，对外暴露容器 80 端口；NodePort 会在每个节点上开放一个端口（范围 30000–32767），通过 `节点IP:端口` 即可访问后端服务。

### 方式二：YAML 清单部署（推荐，便于归档复用）

```bash
kubectl apply -f nginx-deploy.yaml
```

- 解释：读取 `nginx-deploy.yaml` 资源清单，在集群中创建 Deployment 与 Service；清单内容见仓库内 `nginx-deploy.yaml`。

### 3. 查看部署结果

```bash
kubectl get pods
```

- 解释：查看集群中所有 Pod（容器实例），关注状态是否为 `Running`。

```bash
kubectl get svc
```

- 解释：查看所有 Service，记录分配给 Nginx 的 NodePort 端口号。

## 六、故障排查记录

### 故障：ImagePullBackOff（镜像拉取失败）

**现象**：执行 `kubectl get pods`，Nginx Pod 状态为 `ImagePullBackOff`，容器反复重试拉取镜像但一直未成功。

**排查命令**：

```bash
kubectl describe pod <pod名称>
```

- 解释：查看该 Pod 的详细事件日志（Events），定位启动失败的具体原因；`<pod名称>` 替换为 `kubectl get pods` 输出中真实的 Pod 名。

**定位结果**：事件日志中出现连接 `docker.io` 超时（`dial tcp ...:443: i/o timeout`）。原因是所处手机热点网络无法稳定连通境外镜像仓库，镜像拉取失败，容器无法进入 `Running` 状态。

**可选解决方案**：

1. 切换到稳定网络（如 WiFi）后重新拉取镜像；
2. 将镜像地址替换为国内镜像仓库；
3. 在其他环境提前下载镜像，离线导入虚拟机。

**排查思路总结**：`ImagePullBackOff` 常见原因有三类——镜像名称/标签拼写错误、私有镜像缺少拉取凭证、网络无法连通镜像仓库（本次属于第三类）。标准流程：先 `kubectl get pods` 看状态，再 `kubectl describe pod` 看事件，结合事件判断具体原因。

> 详细排查过程见 `notes/troubleshooting.md`。

## 七、清理资源与环境备份

### 1. 清理测试资源

```bash
kubectl delete deployment nginx-demo
```

- 解释：删除 `nginx-demo` Deployment，连带删除其管理的对应 Pod。

```bash
kubectl delete svc nginx-demo
```

- 解释：删除对应的 Service 资源。

### 2. 虚拟机快照备份

在 VirtualBox 中对当前干净、可用的 K3s 集群环境创建系统快照，便于后续恢复复用，避免环境损坏后重装集群。

## 八、常用命令速查

### 1. 查看类

```bash
kubectl get nodes                       # 查看节点及就绪状态
kubectl get pods                        # 查看 Pod 列表与状态
kubectl get svc                         # 查看 Service
kubectl get deployment                   # 查看 Deployment 副本与状态
```

### 2. 排查类

```bash
kubectl describe pod <名称>             # 查看 Pod 详细事件（排错第一命令）
kubectl logs <名称>                      # 查看容器日志
kubectl logs -f <名称>                   # 实时跟踪容器新日志
kubectl exec -it <名称> -- /bin/sh       # 进入容器内部查看文件和进程，exit 退出
```

### 3. 应用管理类

```bash
kubectl create deployment <名称> --image=<镜像>               # 创建 Deployment
kubectl expose deployment <名称> --type=NodePort --port=80    # 暴露 NodePort 服务
kubectl apply -f <yaml文件>                                    # 按 YAML 清单部署/更新
kubectl delete deployment <名称>                               # 删除 Deployment
kubectl delete svc <名称>                                      # 删除 Service
```

### 4. 自愈能力验证

```bash
kubectl delete pod <名称>                # 手动删除 Pod，Deployment 会自动重建新 Pod
kubectl get pods                         # 再次查看，确认新 Pod 被自动拉起
```

> 常见 Pod 状态：`Pending`（等待调度）、`Running`（正常运行）、`ImagePullBackOff`（拉镜像失败）、`CrashLoopBackOff`（容器反复崩溃）。
> ImagePullBackOff 三类原因对照见 `notes/troubleshooting.md`。

## 九、待完成（项目闭环）

- [ ] 切换稳定网络后恢复快照，重新部署 Nginx，成功通过 NodePort 访问默认页面；
- [ ] 补充访问成功截图（节点 Ready、Pod Running、页面访问）；
- [ ] 将文档与截图归档，并推送到 GitHub 远程仓库。

## 十、项目小结

- 在 VirtualBox + Ubuntu 环境下从零完成 K3s 单节点集群搭建与 kubectl 权限配置；
- 掌握 Deployment、Service（NodePort）等基础 K8s 资源的创建与查看；
- 完成一次 `ImagePullBackOff` 故障的定位与分析，熟悉 `kubectl describe` 排查流程；
- 通过虚拟机快照保存可复用环境，避免环境损坏后重装。


