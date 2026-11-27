# 故障排查记录

## 故障一：Pod 状态 ImagePullBackOff（镜像拉取失败）

### 1. 现象

执行 `kubectl get pods` 查看，Nginx Pod 状态为 `ImagePullBackOff`，容器反复重试拉取镜像但未成功。

### 2. 排查过程

第一步：查看 Pod 状态，确认故障类型。

```bash
kubectl get pods
```

第二步：查看 Pod 详细事件日志，定位失败原因。

```bash
kubectl describe pod <pod名称>
```

### 3. 根因分析

事件日志中出现连接 `docker.io` 镜像仓库超时（`dial tcp ...:443: i/o timeout`）。

- 所处环境为手机热点网络，无法稳定连通境外镜像仓库；
- 镜像 `nginx:alpine` 无法拉取，导致容器一直无法进入 `Running` 状态。

### 4. 解决方案（可选）

| 方案 | 说明 |
| ---- | ---- |
| 切换稳定网络 | 更换为可正常访问镜像仓库的 WiFi 后重新部署 |
| 使用国内镜像 | 将镜像地址替换为国内镜像仓库（如阿里云镜像） |
| 离线导入镜像 | 在其他环境提前下载镜像，通过 `crictl`/`docker load` 等方式离线导入 |

### 5. 三类常见原因对照表

| 事件里看到的关键词 | 真实原因 | 解决方向 |
| ---- | ---- | ---- |
| `not found` / `manifest unknown` | 镜像名称或标签拼写错误、镜像不存在 | 核对镜像名和版本标签 |
| 认证类报错 / `denied` | 私有镜像缺少拉取凭证（Secret） | 配置拉取镜像的 Secret |
| `i/o timeout` / `connection refused` / `dial tcp` | 网络连不上镜像仓库（本次属于此类） | 换网络、换国内镜像、离线导入 |

### 6. 标准排查流程

1. `kubectl get pods`：查看 Pod 状态，确认故障类型；
2. `kubectl describe pod <名称>`：查看 Events 事件，定位具体原因；
3. 对照上表判断属于名称、凭证还是网络问题；
4. 处理后再次 `kubectl get pods`，状态变为 `Running` 即恢复。

### 7. 补充排查命令

```bash
kubectl logs <pod名称>
```

- 解释：查看容器内部输出的日志（程序自己打印的信息）；加 `-f` 可实时跟踪新日志：`kubectl logs -f <pod名称>`。

```bash
kubectl exec -it <pod名称> -- /bin/sh
```

- 解释：进入容器内部查看文件和进程；输入 `exit` 退出。

### 8. 自愈能力验证（加分练习）

```bash
kubectl delete pod <pod名称>
```

- 解释：手动删除一个 Pod；Deployment 为保证副本数量，会自动再拉起一个新 Pod。

```bash
kubectl get pods
```

- 解释：再次查看，会看到新名字的 Pod 被自动重建，即 K8s 的自愈能力。

---

## 故障二（记录备用）：YAML 校验失败

### 现象

执行 `kubectl apply -f nginx-deploy.yaml` 时报错 `invalid object to validate`，YAML 格式校验未通过。

### 常见原因

- 缩进错误：YAML 对缩进敏感，同一层级必须对齐；
- 中英文符号混用（如冒号、引号写成全角）；
- 缺少必填字段（如 Deployment 的 `selector`、`template`）。

### 处理建议

- 使用编辑器的 YAML 语法检查功能；
- 重新生成格式标准的清单文件，再执行 `kubectl apply`。

> （注：部分内容由豆包 AI 生成）