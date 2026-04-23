# Linux Conda ALAS

> [!Tip]
> 本文默认读者对 Linux 下的命令行操作有基本了解；  
> 本文默认读者能正常访问 Github 与各官方库；  
> 如遇下载问题，请自行设置国内源或终端代理后再试。

> [!IMPORTANT]
> 本文所演示的环境为 Debian 13 X86_64 无图形界面，其他版本的 Linux 可能会有些许差异，但整体步骤基本相同；  
> 由于 Linux 发行版众多，无法保证每个发行版都能完全适用，若遇到问题请提交 Issues

在 Linux 中使用 Conda 安装与配置 [AzurLaneAutoScript](https://github.com/LmeSzinc/AzurLaneAutoScript) 的指南

---
  
> [!NOTE]
> [Miniforge](https://conda-forge.org/) 是 Conda 环境的轻量级、跨平台发行版

## 1. 安装 Miniforge

1. 在终端中运行下列命令安装 Miniforge

```bash
# 下载 Miniforge 安装脚本
wget -q --show-progress -O Miniforge3-Linux-x86_64.sh https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
# 运行安装脚本
bash Miniforge3-Linux-x86_64.sh -b

# 激活 Miniforge 临时环境
source /root/miniforge3/bin/activate

# 激活环境变量
source ~/.bashrc

# 检查 Miniforge 版本号
conda --version

# 删除 Miniforge 安装脚本
rm Miniforge3-Linux-x86_64.sh
```

> [!CAUTOMATIC]
> 警告：下列命令会自动加载 Miniforge 至 PATH  
> 本教程不使用此方法，本处列出仅为告知

```bash
# 将 Miniforge 写入环境变量
~/miniforge3/bin/conda init bash
```

---

> [!NOTE]
> [Git](https://git-scm.com/) 和 [Adb](https://developer.android.google.cn/tools/adb) 是 ALAS 运行所需工具  

## 2. 安装 Git 及 Adb

1. 在终端中运行下列命令

```bash
# 更新软件包列表并安装 Git 和 Adb
apt update && apt install -y git adb

# 检查 Adb 版本号
adb --version

# 检查 Git 版本号
git --version
```

---

## 3. 下载 AzurLaneAutoScript

1. 使用 Git 拉取 ALAS

```bash
git clone https://github.com/LmeSzinc/AzurLaneAutoScript/
```

2. 切换到 ALAS 目录

```bash
cd AzurLaneAutoScript
```

---

> [!NOTE]
> environment.yml 定义了 ALAS 虚拟环境配置

> [!TIP]
> 也可使用本仓库的 [environment.yml](./environment.yml) 文件

```bash
wget -q --show-progress -O environment.yml https://raw.githubusercontent.com/NEANC/MAC-arm-conda-alas/Linux/environment.yml
```

## 4. 创建并配置 environment.yml 文件

1. 在终端中输入下列命令为 ALAS 目录下新建名为 `environment.yml` 的文件

```bash
nano environment.yml
```

2. 打开文件 `environment.yml` 并填入下列内容，后保存关闭

<details open>
<summary>
📌 点击本行即可折叠下列内容
</summary>

```yaml
name: alas
channels:
  - conda-forge
platforms:
  - linux-64
dependencies:
  - python=3.7.6=h87a0f07_5_cpython
  - av=8.1.0=py37h2f15689_2
  - numpy=1.16.6=py37h9768b45_0
  - scipy=1.4.1=py37h18f9736_2
  - pillow=8.4.0=py37h57d298f_0
  - psutil=5.9.3=py37h5415f19_0
  - pyyaml=6.0=py37h5415f19_4
  - tqdm=4.64.1=py37h89c1867_0
  - lz4=4.0.2=py37h373915f_0
  - pyzmq=22.3.0=py37h0d5d23d_0
  - openssl=1.1.11=h166bdaf_0
  - sqlite=3.41.2=h2797242_0
  - pip=22.3.1=py37h89c1867_0
  - setuptools=65.6.3=py37h89c1867_0
  - wheel=0.38.4=py37h89c1867_0
  - pip:
    - opencv-python==4.5.5.62
    - imageio==2.27.0
    - adbutils==0.11.0
    - uiautomator2==2.16.17
    - uiautomator2cache==0.3.0.1
    - wrapt==1.13.1
    - retrying==1.3.3
    - rich==11.2.0
    - jellyfish==0.11.2
    - inflection==0.5.1
    - pydantic==1.9.2
    - aiofiles==0.8.0
    - prettytable==2.2.1
    - anyio==1.3.1
    - onepush==1.4.0
    - pycryptodome==3.9.9
    - pypresence==4.2.1
    - cnocr==1.2.2
    - mxnet==1.6.0
    - pywebio==1.6.2
    - starlette==0.14.2
    - uvicorn==0.17.6
    - websockets==10.4
    - alas-webapp==0.3.7
    - zerorpc==0.6.3
```

</details>

---

> [!IMPORTANT]
> 如果部分依赖无法安装，请重复执行步骤 5-2

> [!WARNING]
> 步骤 5-2 与 Caution 部分必须在虚拟环境中运行

## 5. 创建并配置虚拟环境

1. 在 ALAS 目录下运行下列命令：

```bash
conda env create -f environment.yml
```

2. 如果部分依赖无法安装，出现类似 `No matching distribution found for XXX` 的报错:

- 在命令行使用 `conda install <无法安装的包名>` 独立安装，例如 `conda install python-graphviz==0.8.4`

  - 安装成功后，打开 `environment.yml` 文件，将对应依赖用 `#` 注释掉，例如 `#- python-graphviz==0.8.4`

    - 保存后在终端运行下列命令

    ```bash
    conda env update --name alas --file environment.yml
    ```

---

> [!IMPORTANT]
> 步骤 6. 需要在 ALAS 目录下操作

## 6. 配置 config/deploy.yaml

1. 在终端运行下列命令，重命名 `deploy.yaml` 文件

```bash
cp config/deploy.template-linux-cn.yaml config/deploy.yaml
```

> [!TIP]
> 若未找到对应路径，请重启终端后再试

2. 在终端逐行运行下列命令，分别查看并记录 `Git`、`Python`、`Adb` 的安装路径

```bash
# 查找 Git
which git

# 查找 Python
which python

# 查找 Adb
which adb
```

3. 打开 ALAS 目录下的 `config/deploy.yaml` 文件，找到并替换路径

```yaml
Git:
  # Filepath of git executable
  GitExecutable: ./toolkit/Git/mingw64/bin/git.exe
  # 把 which git 得到的地址替换这里，例如/usr/bin/git

Python:
  # Filepath of python executable
  PythonExecutable: ./toolkit/python.exe
  # 把 which python 得到的地址替换这里，例如/opt/homebrew/Caskroom/miniforge/base/envs/alas/bin/python3

Adb:
  # Filepath of ADB executable
  AdbExecutable: ./toolkit/Lib/site-packages/adbutils/binaries/adb.exe
  # 把 which adb 得到的地址替换这里
```

4. 阅读 [ALAS 安装 WIKI](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Installation_cn) ，根据 [编辑安装设置](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Installation_cn#%E7%BC%96%E8%BE%91%E5%AE%89%E8%A3%85%E8%AE%BE%E7%BD%AE) 一节修改 `config/deploy.yaml` 文件

---

> [!TIP]
> 当 ALAS WEB GUI 正确运行后，只要这个终端没关闭，ALAS 就不会终止运行

## 7. 运行 ALAS

1. 激活环境

```bash
# 激活 ALAS 虚拟环境
conda activate alas
```

2. 进入脚本目录

```bash
cd AzurLaneAutoScript
```

3. 运行 GUI

```bash
python gui.py
```

4. 打开浏览器访问 `http://127.0.0.1:22267`，即可看到 ALAS WEB GUI

---

> [!IMPORTANT]
> 后续可直接运行 sh 脚本，而不是按照步骤 7. 来运行 ALAS  
> 若使用远程桌面或在 WIN 中编写后传输到 MAC；请参照 [附录 换行符转换](#附录-换行符转换)  
> 或使用本仓库的 [run_alas.sh](./run_alas.sh) 文件

> [!WARNING]
> 若初始化 Conda 失败，请按下列步骤修改 `run_alas.sh` 文件：  
> 1. 若使用 `eval "$(conda shell.bash hook)"` 初始化 Conda 失败，请在初始化 Conda 前激活环境变量 `source ~/.zshrc`  
> 2. 若 `1.` 失败请使用 `conda init` 来初始化 Conda  
> 3. 若以上步骤均无效，请提交 Issues

> [!CAUTION] 
> 使用脚本运行前，必须进行下列操作：  
> 1. 修改 `cd /Users/<yourname>/AzurLaneAutoScript` 为实际路径  
> 2. 修改脚本文件权限 `chmod +x run_alas.sh`

## 8. 使用脚本运行 ALAS

创建并配置 `run_alas.sh` 文件

1. 在终端执行下列代码，创建脚本文件

```bash
nano run_alas.sh
```

2. 编辑脚本文件

```bash
#!/bin/bash

# 初始化 Conda
source /root/miniforge3/bin/activate

# 激活 alas 环境
conda activate alas

# 切换到 ALAS 目录
cd AzurLaneAutoScript
# 手动修改该行中的路径为 ALAS 目录，例：/Users/Dreamry2C/AzurLaneAutoScript 或 /Users/NEANC/Downloads/AzurLaneAutoScript

# 运行 gui.py
python gui.py
```

3. 修改脚本文件权限

```bash
chmod +x run_alas.sh
```

4. 运行脚本

```bash
./run_alas.sh
```

---

## 附录 ALAS 运行后自动运行指定配置

修改 `./config/deploy.yaml` 中的 `Run` 参数，示例已在配置中列出

![Run 参数详细](./Image/deploy-RUN.png)

---

## 附录 换行符转换

若使用远程桌面（WIN 到 MAC）部署脚本或在 WIN 中编写后传输到 MAC 中；  
请使用 `dos2unix` 将脚本文件换行符转换为 UNIX 标准。

```bash
# 安装 dos2unix
brew install dos2unix

# 验证 dos2unix 版本
dos2unix --version

# 使用 dos2unix 转换换行符
dos2unix run_alas.sh
```

---

## 附录 删除虚拟环境

```bash
# 退出虚拟环境
conda deactivate
 
# 查看虚拟环境列表
conda env list

# 删除 ALAS 虚拟环境
conda remove -n  alas --all

# 若重命名过 ALAS 虚拟环境，请自行参照下列命令自行删除虚拟环境
conda remove -n 需要删除的环境名 --all
```

---

## 附录 终端单次临时代理设置

在终端中运行即可

```bash
# <port> 为代理端口
export http_proxy="http://127.0.0.1:<port>"
export https_proxy="http://127.0.0.1:<port>"
```
