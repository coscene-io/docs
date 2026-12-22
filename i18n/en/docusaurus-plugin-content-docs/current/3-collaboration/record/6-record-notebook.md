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

To keep dependencies available across restarts, extend the default image. This example installs `mcap` to parse MCAP data. Counting files alone does not require the package.

1. Copy the full default image reference from **Create Environment**. Follow [Push an image](../../image/3-push-image.md) to sign in to your organization's registry. Make sure you can pull the base image locally.
2. Create a `Dockerfile` in an empty directory on your computer:

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}
RUN python -m pip install --no-cache-dir mcap==1.2.2
RUN python -c "import ipykernel, jupyterlab, mcap"
```

3. Replace the two variables below with your image references. Use a new tag to avoid overwriting an existing version. These commands target Linux x86-64. Push only after the local check passes.

```bash
BASE_IMAGE='default-image-reference-from-the-form'
IMAGE='registry.example.com/your-namespace/record-analysis:v1'
docker build --platform linux/amd64 --build-arg BASE_IMAGE="$BASE_IMAGE" -t "$IMAGE" .
docker run --rm --platform linux/amd64 --user 1000:100 --entrypoint /bin/sh "$IMAGE" \
  -ec 'jupyter lab --version && python -c "import mcap; print(mcap.__version__)"'
docker push "$IMAGE"
```

4. On the record, click **Create Environment**. Select the new tag from your organization's images or enter the full image reference. After startup, run `import mcap` in a cell to verify the installation.

The platform starts JupyterLab as a non-root user (UID 1000, GID 100). Keep `/bin/sh`, `seq`, `python`, `jupyter lab` and the Python kernel available to this user. The platform supplies the startup command, so install dependencies at build time rather than relying on a custom entrypoint.

## Use a GPU {#gpu}

Your cluster must support GPUs and have available quota. Set **GPU count** to `1` in **Create Environment**, adjust CPU and memory for your workload, then create and start the environment. Python code does not automatically run on the GPU.

Check the device model and memory in a cell:

```python
!nvidia-smi --query-gpu=name,memory.total --format=csv
```

![Workspace, read-only mount, MCAP file count and GPU memory in JupyterLab](./img/record-notebook-result.jpg)

The example shows one NVIDIA L4. Your device may differ. Requesting a GPU does not install PyTorch. To use PyTorch:

1. On the [PyTorch installation page](https://pytorch.org/get-started/locally/), select Linux, Pip, Python and a CUDA version compatible with the cluster driver.
2. Add the generated command to the Dockerfile above. Use `RUN python -m pip install`, keeping the package names and index options. Build and push a new tag, then use it to create an environment with one GPU.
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
