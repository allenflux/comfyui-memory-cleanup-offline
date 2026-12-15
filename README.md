# Memory Cleanup

简体中文 · [English](README.en.md)

## 简介

将内存和显存清理放到工作流的指定位置。

**主要功能**

- 提供独立的内存和显存清理节点
- 可分别控制模型卸载与缓存释放
- 清理节点可透传任意上游数据

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>在两次采样之间清理显存</summary>

在两个内存或显存占用较高的步骤之间插入清理节点，用数据连线指定清理时机。按需卸载模型或释放缓存后，原数据会继续传给下一步。

相关节点　[🎈VRAM-Cleanup](#node-2)

![在两次采样之间清理显存](docs-cn/art/workflow.svg)

![🎈VRAM-Cleanup 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>关闭清理并传递文本</summary>

将 `offload_model` 和 `offload_cache` 都设为 `false`，让文本直接传给下游。

示例节点　[🎈VRAM-Cleanup](#node-2)

![关闭清理并传递文本](docs-cn/art/node-002.svg)

</details>

<details>
<summary>分别配置内存和显存清理</summary>

![分别配置内存和显存清理](1.png)

</details>

## ComfyUI 工作流

[关闭清理并传递文本 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/146-cleanup-disabled-passthrough.json)

预览文本应包含 `keep-models-loaded`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-memory-cleanup-offline@1.1.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `🎈VRAM-Cleanup`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>🎈RAM-Cleanup</summary>

工作流标识 `RAMCleanup`　·　菜单 `Memory Management`

![🎈RAM-Cleanup · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clean_file_cache` | `BOOLEAN` | 布尔值 |
| 必填 | `clean_processes` | `BOOLEAN` | 布尔值 |
| 必填 | `clean_dlls` | `BOOLEAN` | 布尔值 |
| 必填 | `retry_times` | `INT` | 1 ～ 10 |
| 可选 | `anything` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |

可作为工作流执行终点。

</details>

<a name="node-2"></a>

<details>
<summary>🎈VRAM-Cleanup</summary>

工作流标识 `VRAMCleanup`　·　菜单 `Memory Management`

![🎈VRAM-Cleanup · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `offload_model` | `BOOLEAN` | 布尔值 |
| 必填 | `offload_cache` | `BOOLEAN` | 布尔值 |
| 可选 | `anything` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |

可作为工作流执行终点。

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
