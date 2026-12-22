---
sidebar_position: 6
---

# 在记录中使用 Jupyter Notebook

在记录详情页的「代码分析」中创建 Jupyter 环境，就能直接用 Python 读取记录文件，无需先下载数据。下面以统计记录中的 MCAP 文件为例。第一次使用可以选择默认镜像，不需要 GPU。

## 创建环境 {#create}

1. 在项目的「记录」列表中打开一条记录，选择「代码分析」，点击【创建环境】。
2. 输入环境名称，例如 `record-analysis`。保留默认镜像，设置 CPU 为 0.5 核、内存为 1024 MiB、GPU 数量为 0。需要 GPU 时，先看[使用 GPU](#gpu)。
3. 设置闲置自动停止时间。保留记录挂载路径 `/cos/files`，不勾选【允许写入记录文件】。本例不需要项目资源，可以取消勾选【挂载项目资源】。
4. 点击【创建并启动】。状态变为「运行中」后，点击【打开】进入 JupyterLab。下图的运行实例申请了 1 张 GPU。

![创建环境时选择镜像、运行规格、闲置时间和挂载方式](./img/record-notebook-create.jpg)

![在代码分析页打开运行中的环境](./img/record-notebook-running.jpg)

## 读取记录文件 {#read-files}

在 JupyterLab 的 Launcher 中，点击 **Notebook** 下的 **Python 3 (ipykernel)**。在第一个单元格中输入以下代码，按 **Shift + Enter** 运行。

![选择 Notebook 下的 Python 内核](./img/record-notebook-launcher.jpg)

```python
from pathlib import Path
import os

files = Path('/cos/files')
print('Workspace:', Path.cwd())
print('Read-only:', bool(os.statvfs(files).f_flag & os.ST_RDONLY))
print('MCAP files:', len(list(files.glob('*.mcap'))))
```

`Read-only: True` 表示记录以只读方式挂载。示例只统计记录根目录下的 `.mcap` 文件。若文件在子目录中，改用 `files.rglob('*.mcap')`。如果创建时修改了挂载路径，也要修改代码中的路径。

| 目录 | 用途 |
| --- | --- |
| `/cos/notebook` | 环境的持久化工作目录。在这里保存 Notebook 和分析结果，停止后再次启动同一环境即可继续使用。 |
| `/cos/files` | 当前记录的默认挂载目录，默认只读。 |
| `/cos/resources` | 可选的项目共享资源目录，默认只读，适合读取模型和配置文件。 |

:::warning
勾选【允许写入记录文件】后，在挂载目录中修改或删除文件会直接影响原记录。试验代码时请把结果写到工作目录。
:::

## 构建自定义镜像 {#custom-image}

需要在每次启动时使用相同的依赖，可以在默认镜像上安装额外的 Python 包。以下示例安装 `mcap`，用于解析文件内容。仅统计文件数量不需要安装此包。

1. 在【创建环境】中复制完整的默认镜像地址。按[推送镜像](../../image/3-push-image.md)登录组织镜像仓库，确认本机能拉取基础镜像。
2. 在本机空目录中创建名为 `Dockerfile` 的文件：

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}
RUN python -m pip install --no-cache-dir mcap==1.2.2
RUN python -c "import ipykernel, jupyterlab, mcap"
```

3. 将下面两个变量替换为实际地址。目标镜像使用新标签，避免覆盖已有版本。以下命令适用于 Linux x86-64 环境；运行检查成功后再推送。

```bash
BASE_IMAGE='创建页中的完整默认镜像地址'
IMAGE='仓库域名/组织命名空间/record-analysis:v1'
docker build --platform linux/amd64 --build-arg BASE_IMAGE="$BASE_IMAGE" -t "$IMAGE" .
docker run --rm --platform linux/amd64 --user 1000:100 --entrypoint /bin/sh "$IMAGE" \
  -ec 'jupyter lab --version && python -c "import mcap; print(mcap.__version__)"'
docker push "$IMAGE"
```

4. 回到记录，点击【创建环境】→【从组织镜像选择】，选择刚推送的版本，或填写完整镜像地址。启动后在单元格中运行 `import mcap` 确认依赖可用。

平台以非 root 用户（UID 1000、GID 100）启动 JupyterLab。保留基础镜像中的 `/bin/sh`、`seq`、`python`、`jupyter lab` 和 Python 内核，确保该用户能读取依赖。平台会指定启动命令，依赖应在构建时安装，不要只放在自定义入口脚本中。

## 使用 GPU {#gpu}

环境所在集群需要支持 GPU 且有可用配额。在【创建环境】中将【GPU 数量】设为 `1`，按任务需要调整 CPU 和内存，再创建并启动。普通 Python 代码不会自动使用 GPU。

先在单元格中查看 GPU 型号和显存：

```python
!nvidia-smi --query-gpu=name,memory.total --format=csv
```

![实测工作目录、只读挂载、MCAP 文件数量和单卡显存](./img/record-notebook-result.jpg)

示例中识别到一张 NVIDIA L4，实际型号取决于调度结果。申请 GPU 不会自动安装 PyTorch。若要使用 PyTorch：

1. 在 [PyTorch 安装页](https://pytorch.org/get-started/locally/)选择 Linux、Pip、Python 和与集群驱动兼容的 CUDA 版本。
2. 将生成的安装命令加到上面的 Dockerfile 中，使用 `RUN python -m pip install` 并保留命令中的包名和镜像源参数。构建、推送新标签，用它创建单卡环境。
3. 在新环境的 Notebook 中运行以下代码。输出 `cuda:0 6` 表示张量在第一张 GPU 上完成了求和。

```python
import torch

assert torch.cuda.is_available(), "CUDA unavailable"
x = torch.tensor([1, 2, 3], device="cuda")
print(x.device, x.sum().item())  # cuda:0 6
```

如果环境一直在启动，先检查环境状态提示和 GPU 配额。如果 `nvidia-smi` 能列出设备但 PyTorch 无法使用 CUDA，请检查当前内核安装的是否为 CPU 版 PyTorch，以及 CUDA 版本与驱动是否兼容。

## 保存和停止 {#stop}

点击 JupyterLab 的保存按钮，把文件保存为 `/cos/notebook/record-analysis.ipynb`。完成分析后点击【停止】释放算力，尤其是 GPU。关闭浏览器标签页不会立即停止环境。没有活跃任务和连接时，环境会在设定的闲置时间后自动停止。

停止会中断执行并清空内核中的变量，但保留工作目录。下次从记录的「代码分析」或项目左侧的「代码分析」找到同一环境，启动后打开已保存的文件，重新运行所需单元格。不要用【删除】代替【停止】，删除环境会清理其工作目录。
