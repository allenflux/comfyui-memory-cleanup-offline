# Comfyui Memory Cleanup

将内存和显存清理放到工作流的指定位置。用数据连线控制执行顺序，在两个高占用步骤之间按需卸载模型或释放缓存。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/146-cleanup-disabled-passthrough.json)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["定位显存占用高的步骤"] --> B["在两步之间接入清理节点"] --> C["选择卸载模型或缓存"] --> D["将原数据传给下一步"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.1.6**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-memory-cleanup-offline@1.1.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **🎈RAM-Cleanup**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🎈RAM-Cleanup](#node-1) | `RAMCleanup` | 4 / 1 | `*` |
| [🎈VRAM-Cleanup](#node-2) | `VRAMCleanup` | 2 / 1 | `*` |

<a name="node-1"></a>

### 🎈RAM-Cleanup

工作流标识 `RAMCleanup`　·　菜单 `Memory Management`

```mermaid
flowchart LR
    N["RAM-Cleanup"]
    A["clean_file_cache · BOOLEAN<br/>clean_processes · BOOLEAN<br/>clean_dlls · BOOLEAN<br/>retry_times · INT"] -->|必填| N
    B["anything · *"] -->|可选| N
    N -->|输出| Z["output · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clean_file_cache` | `BOOLEAN` | 布尔值 |
| 必填 | `clean_processes` | `BOOLEAN` | 布尔值 |
| 必填 | `clean_dlls` | `BOOLEAN` | 布尔值 |
| 必填 | `retry_times` | `INT` | 1 ～ 10 |
| 可选 | `anything` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |

可作为工作流执行终点。

<a name="node-2"></a>

### 🎈VRAM-Cleanup

工作流标识 `VRAMCleanup`　·　菜单 `Memory Management`

```mermaid
flowchart LR
    N["VRAM-Cleanup"]
    A["offload_model · BOOLEAN<br/>offload_cache · BOOLEAN"] -->|必填| N
    B["anything · *"] -->|可选| N
    N -->|输出| Z["output · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `offload_model` | `BOOLEAN` | 布尔值 |
| 必填 | `offload_cache` | `BOOLEAN` | 布尔值 |
| 可选 | `anything` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |

可作为工作流执行终点。

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-memory-cleanup-offline

Offline-ready, memory-guarded repackaging of [Comfyui-Memory_Cleanup](https://github.com/LAOGOU-666/Comfyui-Memory_Cleanup) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
