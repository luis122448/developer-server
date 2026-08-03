# comfyui

Node-graph image and video generation, running on the **dev-005** Strix Halo APU
(Radeon 8060S, gfx1151) through ROCm. The image ships a full ROCm 7.x userspace and
a gfx1151 PyTorch build, so nothing ROCm-related is installed on the host — only the
in-tree `amdgpu` kernel driver is required, and that is already present.

This stack runs on dev-005 only. No other node in the fleet has a usable compute GPU.

## How to start the service

```bash
cd docker/comfyui
cp .env.example .env
docker compose up -d
```

Web UI: **8188**

Verify the GPU is visible before debugging anything else:

```bash
docker exec comfyui python -c "import torch; p=torch.cuda.get_device_properties(0); print(p.gcnArchName, p.total_memory/1024**3)"
```

Expected: `gfx1151 96.0`.

## Data

| Volume             | Contents                                                     |
| ------------------ | ------------------------------------------------------------ |
| `comfyui-models`   | Model weights, ~28 GB. Subdirectories match `extra_model_paths.yaml`. |
| `comfyui-outputs`  | Generated images and videos.                                 |
| `comfyui-miopen`   | MIOpen kernel cache. Small, but see the cold-start note below. |

`/opt/set_extra_paths.sh` runs on every start and regenerates
`extra_model_paths.yaml` pointing at `/root/comfy-models`. Do not edit that file
by hand; it is overwritten.

## Models

Downloaded into `comfyui-models`:

| File                          | Path in volume      | Size     |
| ----------------------------- | ------------------- | -------- |
| `Chroma1-HD.safetensors`      | `diffusion_models/` | 17.80 GB |
| `t5xxl_fp16.safetensors`      | `text_encoders/`    | 9.79 GB  |
| `ae.safetensors`              | `vae/`              | 0.34 GB  |

Chroma is an 8.9B DiT derived from FLUX.1-schnell, Apache 2.0. It needs **no CLIP-L** —
it dropped Flux's dual encoder and runs on T5-XXL alone.

To add a model:

```bash
docker exec comfyui curl -fL -o /root/comfy-models/diffusion_models/<file> <url>
```

## First-time setup notes

- **`CLIPLoader` type must be `chroma`, not `flux`.** Many guides say `flux`; that
  routes T5 down the wrong path and produces noise. The `chroma` enum exists natively
  in ComfyUI 0.22.0 (`CHROMA = 15` in `comfy/sd.py`), so no custom nodes are needed.
- Chroma1-HD reference settings: **CFG 3.0, 40 steps**.
- **First generation takes minutes longer than later ones.** MIOpen compiles its
  kernels on a cold cache. The `comfyui-miopen` volume is what keeps that cost paid
  once instead of on every container restart.
- `--disable-mmap` is not optional. `mmap` above 64 GB is pathologically slow on
  gfx1151, which is an open ROCm issue.
- Throughput can drop sharply on the second and later queued prompts, because the HIP
  caching allocator keeps freed blocks in a layout the iGPU handles badly. If that
  happens, `POST {"unload_models":true,"free_memory":true}` to `/free` between prompts.
  `--cache-none` and `--disable-smart-memory` already mitigate most of it.

## Gotchas

- **Do not set `HSA_OVERRIDE_GFX_VERSION`.** gfx1151 is natively supported here.
  Spoofing gfx1100 to reach the faster Flash Attention kernels compiles and then
  crashes, because those kernels assume wave64 and gfx1151 is wave32.
- **Do not set `PYTORCH_TUNABLEOP_ENABLED`, `MIOPEN_FIND_MODE=FAST` or
  `ROCBLAS_USE_HIPBLASLT=1`.** All three are reported to degrade performance or crash
  the display server on this architecture. `hipBLASLt` falls back to `hipBLAS` on
  gfx1151 anyway.
- **Sage Attention is slower on AMD**, not faster. Do not port that habit from NVIDIA.
- **Do not set `--memory` or cgroup limits.** On unified memory they fight the GTT
  allocator and produce kernel OOM kills instead of a graceful failure.
- `group_add` resolves `video`/`render` against the container's `/etc/group`. It works
  as-is on Arch. If the GPU vanishes after a base-image change, substitute the numeric
  host GIDs from `getent group render video`.
