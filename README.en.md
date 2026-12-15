# Memory Cleanup

[简体中文](README.md) · English

## About

Insert RAM or VRAM cleanup between memory-intensive stages. The data connection determines when cleanup runs and passes the input onward.

**Features**

- Use separate cleanup nodes for RAM and VRAM
- Control model offloading and cache release independently
- Pass upstream data through a cleanup node

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Free VRAM between sampling passes</summary>

1. Identify a memory-intensive stage.
2. Insert cleanup between stages.
3. Unload models or clear caches.
4. Pass the data onward.

Nodes · [🎈VRAM-Cleanup](#node-2)

![Free VRAM between sampling passes (Chinese diagram)](docs-cn/art/workflow.svg)

![🎈VRAM-Cleanup wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Pass text through without cleanup</summary>

With `offload_model` and `offload_cache` both set to `false`, the text passes through unchanged.

Example node · [🎈VRAM-Cleanup](#node-2)

![Pass text through without cleanup](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Configure RAM and VRAM cleanup separately</summary>

![Configure RAM and VRAM cleanup separately](1.png)

</details>

## ComfyUI workflow

[Pass text through without cleanup · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/146-cleanup-disabled-passthrough.json)

The preview should contain `keep-models-loaded`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-memory-cleanup-offline@1.1.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `🎈VRAM-Cleanup`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>🎈RAM-Cleanup</summary>

Workflow ID `RAMCleanup` · Menu `Memory Management`

![🎈RAM-Cleanup · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clean_file_cache` | `BOOLEAN` | Boolean |
| Required | `clean_processes` | `BOOLEAN` | Boolean |
| Required | `clean_dlls` | `BOOLEAN` | Boolean |
| Required | `retry_times` | `INT` | 1 to 10 |
| Optional | `anything` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |

This node can serve as a workflow output.

</details>

<a name="node-2"></a>

<details>
<summary>🎈VRAM-Cleanup</summary>

Workflow ID `VRAMCleanup` · Menu `Memory Management`

![🎈VRAM-Cleanup · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `offload_model` | `BOOLEAN` | Boolean |
| Required | `offload_cache` | `BOOLEAN` | Boolean |
| Optional | `anything` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
