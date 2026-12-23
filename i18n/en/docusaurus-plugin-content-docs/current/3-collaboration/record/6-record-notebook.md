---
sidebar_position: 6
---

# Use Jupyter Notebook with a record

Create a Jupyter environment from **Code Analysis** on a record to read its files in Python without downloading them first. This example counts MCAP files using the default image. No GPU is required for the count.

## Create an environment {#create}

1. Open a record in your project's **Records** list. Select **Code Analysis** and click **Create Environment**.
2. Enter a name such as `record-analysis`. Keep the default image and set CPU to 0.5 cores, memory to 1024 MiB and GPU count to 0. For accelerated workloads, see [Use a GPU](#gpu) first.
3. Set an idle timeout. Keep the record mounted at `/cos/files` and leave write access disabled. Clear the project resources checkbox for this example.
4. Click **Create and Start**. When the status changes to **Running**, click **Open** to launch JupyterLab. The running environment shown below uses one GPU.

![Image, compute, idle timeout and mount settings](./img/record-notebook-create.jpg)

![Open a running environment from Code Analysis](./img/record-notebook-running.jpg)

## Read record files {#read-files}

In the JupyterLab Launcher, select **Python 3 (ipykernel)** under **Notebook**. Enter this code in the first cell and press **Shift + Enter**.

![Select the Python kernel under Notebook](./img/record-notebook-launcher.jpg)

```python
from pathlib import Path
import os

files = Path('/cos/files')
print('Workspace:', Path.cwd())
print('Read-only:', bool(os.statvfs(files).f_flag & os.ST_RDONLY))
print('MCAP files:', len(list(files.glob('*.mcap'))))
```

`Read-only: True` confirms the record is mounted read-only. The example counts only `.mcap` files at the root of the record. Use `files.rglob('*.mcap')` to include subdirectories. If you changed the mount path, update the path in the code.

| Directory | Purpose |
| --- | --- |
| `/cos/notebook` | Persistent workspace for this environment. Save notebooks and results here to use them after a restart. |
| `/cos/files` | Default mount point for the current record. Read-only by default. |
| `/cos/resources` | Optional shared project resources, such as models and configuration files. Read-only by default. |

:::warning
If you enable write access to record files, edits and deletions in the mount affect the original record. Write experimental results to the workspace instead.
:::

## Build a custom image {#custom-image}

To add Python dependencies, [extend the default image](#extend-image). To choose a CUDA version or system packages, [start from another base image](#cuda-image). Pick one approach and create a `Dockerfile` in an empty directory. Both examples target Linux x86-64.

### Image requirements {#image-requirements}

[Jupyter K8s application images](https://jupyter-k8s.readthedocs.io/en/latest/concepts/workspaces/application-image.html) can serve any HTTP application, and the platform can override their startup commands. **Serving HTTP alone is not enough for a coScene record notebook.** coScene overrides the image's `ENTRYPOINT` and `CMD` and runs `jupyter lab` directly from `/cos/notebook`.

| Check | coScene requirements |
| --- | --- |
| Commands and dependencies | Provide `/bin/sh` and put `seq`, `sleep`, `python` and `jupyter` on `PATH`. We recommend JupyterLab 4, Jupyter Server 2 and `ipykernel`. Do not rely on a login script to activate a virtual environment. |
| Runtime user | The environment runs as UID 1000 and GID 100 without privilege escalation. This user needs a writable `HOME`, access to dependencies and permission to start kernels. Do not install packages as root at startup. |
| Routing and configuration | The platform sets the listener to `0.0.0.0:8888`, the root directory to `/cos` and the instance URL prefix via `JUPYTER_BASE_URL`. Preserve the injected `JUPYTER_CONFIG_PATH` and read-only mount at `/etc/coscene/jupyter` for embedding and idle detection. Do not hard-code the URL prefix or set a separate login password. |
| Mounts | Runtime mounts hide files at the same paths in the image. Install dependencies outside the mounts, for example in `/opt/venv`, not in `/cos/notebook` or `/cos/files`. |

### Option 1: Extend the default image {#extend-image}

This example installs `mcap` to parse MCAP data. You do not need it just to count files.

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}
RUN python -m pip install --no-cache-dir mcap==1.2.2
RUN python -c "import ipykernel, jupyterlab, mcap"
```

Copy the full default image reference from **Create Environment**. Make sure you can pull it locally. Follow [Push an image](../../image/3-push-image.md) to sign in to your organization's registry and replace both variables below.

```bash
BASE_IMAGE='default-image-reference-from-the-form'
IMAGE='registry.example.com/your-namespace/record-analysis:v1'
docker build --platform linux/amd64 --build-arg BASE_IMAGE="$BASE_IMAGE" -t "$IMAGE" .
```

### Option 2: Start from an NVIDIA CUDA image {#cuda-image}

This base image provides the CUDA runtime, not JupyterLab or PyTorch. The example creates a non-root user and puts the virtual environment on `PATH`. Check which CUDA versions your cluster driver supports with your administrator. For PyTorch, add the installation command described in [Use a GPU](#gpu) before building.

```dockerfile
FROM nvidia/cuda:12.6.3-base-ubuntu22.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates coreutils python3 python3-venv \
    && rm -rf /var/lib/apt/lists/*
ENV PATH="/opt/venv/bin:${PATH}" HOME=/home/notebook
RUN python3 -m venv /opt/venv \
    && python -m pip install --no-cache-dir "jupyterlab>=4,<5" \
       "jupyter-server>=2,<3" "ipykernel>=6" mcap==1.2.2

# Install any additional Python packages before USER.
RUN useradd --create-home --uid 1000 --gid 100 --home-dir "$HOME" notebook
USER 1000:100
RUN jupyter lab --version && python -c "import ipykernel, mcap"
```

Sign in to your organization's registry, replace the target reference and build with a new tag:

```bash
IMAGE='registry.example.com/your-namespace/record-analysis:cuda-v1'
docker build --platform linux/amd64 -t "$IMAGE" .
```

### Verify and use the image {#verify-image}

In the same terminal, override the entrypoint and check commands and dependencies as the platform user. This check does not require a GPU or verify CUDA availability.

```bash
docker run --rm --platform linux/amd64 --user 1000:100 --entrypoint /bin/sh "$IMAGE" \
  -ec 'seq 1 2 >/dev/null && sleep 0 && test -w "$HOME" && jupyter lab --version && python -c "import ipykernel, jupyter_server, mcap; print(mcap.__version__)"'
```

If the check passes, run `docker push "$IMAGE"`. On the record, click **Create Environment**. Choose the new tag from your organization's images or enter a full image reference that the cluster can pull. Run `import mcap` in a cell. If the module is missing, run `import sys; print(sys.executable)` to check that the kernel uses the Python environment where you installed the package.

## Use a GPU {#gpu}

Your cluster must support GPUs and have available quota. Set **GPU count** to `1` in **Create Environment**, adjust CPU and memory for your workload, then create and start the environment. Python code does not automatically run on the GPU.

Check the device model and memory in a cell:

```python
!nvidia-smi --query-gpu=name,memory.total --format=csv
```

![Workspace, read-only mount, MCAP file count and GPU memory in JupyterLab](./img/record-notebook-result.jpg)

The example shows one NVIDIA L4. Your device may differ. Requesting a GPU does not install PyTorch. To use PyTorch:

1. On the [PyTorch installation page](https://pytorch.org/get-started/locally/), select Linux, Pip, Python and a CUDA version compatible with the cluster driver.
2. Add the command after the dependency installation step in your chosen Dockerfile. In the CUDA example, place it before `USER 1000:100`. Use `RUN python -m pip install`, keeping the package names and index options. Build and push a new tag, then use it to create an environment with one GPU.
3. Run the following cell. The output `cuda:0 6` confirms that the first GPU computed the sum.

```python
import torch

assert torch.cuda.is_available(), "CUDA unavailable"
x = torch.tensor([1, 2, 3], device="cuda")
print(x.device, x.sum().item())  # cuda:0 6
```

If startup stalls, check the environment status and GPU quota. If `nvidia-smi` lists a device but PyTorch cannot use CUDA, check for a CPU-only build in the active kernel and verify CUDA driver compatibility.

## Save and stop {#stop}

Click Save in JupyterLab and save the file as `/cos/notebook/record-analysis.ipynb`. Click **Stop** when finished to release compute resources, especially GPUs. Closing the browser tab does not immediately stop the environment. With no active tasks or connections, the environment stops after the idle timeout.

Stopping interrupts running code and clears kernel variables but preserves the workspace. Find the same environment under **Code Analysis** on the record or in the project sidebar, start it, open the saved file and rerun the cells you need. Do not use **Delete** instead of **Stop**: deleting an environment removes its workspace.
