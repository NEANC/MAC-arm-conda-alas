# MAC ARM Conda ALAS

> [!Tip]
> 本文默认读者对 macOS 下的命令行操作有基本了解；  
> 本文默认读者能正常访问 Github 与各官方库；  
> 如遇下载问题，请自行设置国内源或终端代理后再试。

在 Mac ARM 中使用 Pixi 安装与配置 [AzurLaneAutoScript](https://github.com/LmeSzinc/AzurLaneAutoScript) 的指南

---

> [!NOTE]
> [HomeBrew](https://brew.sh/zh-cn/) 是 macOS 的包管理器

## 1. 安装 HomeBrew

1. 打开终端（Terminal）

2. 在终端中运行下列命令安装 HomeBrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

> [!Tip]
> 本文使用 macOS 中默认的环境变量 .zshrc 进行配置

> [!IMPORTANT]
> .zshrc 环境变量会在每次启动终端时自动生效，因此后续无需手动激活环境变量

3. 配置环境变量，在终端中逐行运行下列命令

```bash
# 创建 .zshrc，并写入 Homebrew 环境变量配置
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc

# 激活环境变量
source ~/.zshrc
```

4. 验证安装

```bash
# 检查 HomeBrew 版本号
brew --version
```

---

> [!NOTE]
> [Git](https://git-scm.com/) 和 [Adb](https://developer.android.google.cn/tools/adb) 是 ALAS 运行所需工具  
> [Pixi](https://pixi.prefix.dev/) 是 Miniforge 的下一代

## 2. 使用 HomeBrew 安装 Pixi 与 Git 及 Adb

1. 在终端中运行下列命令

```bash
brew install pixi git android-platform-tools
```

2. 在终端逐行运行下列命令，验证是否安装成功

```bash
# 检查 Adb 版本号
adb --version

# 检查 Git 版本号
git --version

# 检查 Pixi 版本号
pixi --version
```

> [!TIP]
> 若 Pixi 安装失败请阅读 [附录 手动安装 Pixi](#附录-手动安装-Pixi)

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
> pixi.toml 定义了 ALAS 虚拟环境配置

## 4. 下载 pixi.toml 文件

1. 在终端中输入下列命令下载 `pixi.toml` 文件

```bash
curl -O https://raw.githubusercontent.com/Dreamry2C/MAC-arm-conda-alas/master/pixi.toml
```

> [!TIP]
> 若下载失败可使用国内源/代理加速，若均失败请阅读 [附录 配置 pixi.toml 文件](#附录-配置-pixitoml-文件)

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

> [!CAUTION]
> 1. 更新至 macOS v15.4.1 版本后，虚拟环境出错(错误信息参照 [#4](https://github.com/Dreamry2C/MAC-arm-conda-alas/issues/4))，在终端激活虚拟环境后运行下列命令  
> 2. 若还是出错，请尝试删除 [ALAS 虚拟环境](#附录-删除虚拟环境) 后重新执行 [步骤 5](#5-创建并配置虚拟环境)

```bash
# 安装指定版本的 libgfortran5
conda install "libgfortran5>=14"
```

文献来源：
[MacOS Sequoia 15.4.1 更新引发了重复 R 路径的错误](https://stackoverflow.com/a/79592182)

---

> [!IMPORTANT]
> 步骤 6. 需要在 ALAS 目录下操作  
> 该预设已经配置好地址与依赖路径，正常情况下无需再次修改

## 6. 配置 config/deploy.yaml

1. 在终端运行下列命令，重命名 `deploy.yaml` 文件

```bash
cp config/deploy.template-linux-cn.yaml config/deploy.yaml
```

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

> [!CAUTION]
> 若报告未找到 `Git`、`Python`、`Adb` 路径，请阅读 [附录 填写依赖路径](#附录-填写依赖路径)

---

> [!IMPORTANT]
> 后续可直接运行 sh 脚本，而不是按照步骤 7. 来运行 ALAS  
> 若使用远程桌面或在 WIN 中编写后传输到 MAC；请参照 [附录 换行符转换](#附录-换行符转换)  
> 或使用本仓库的 [run_alas.sh](./run_alas.sh) 文件

> [!WARNING]
> 若初始化 Conda 失败，请按下列步骤修改 `run_alas.sh` 文件：
>
> 1. 若使用 `eval "$(conda shell.bash hook)"` 初始化 Conda 失败，请在初始化 Conda 前激活环境变量 `source ~/.zshrc`
> 2. 若 `1.` 失败请使用 `conda init` 来初始化 Conda
> 3. 若以上步骤均无效，请提交 Issues

> [!CAUTION]
> 使用脚本运行前，必须进行下列操作：
>
> 1. 修改 `cd /Users/<yourname>/AzurLaneAutoScript` 为实际路径
> 2. 修改脚本文件权限 `chmod +x run_alas.sh`

## 8. 使用脚本运行 ALAS

1. 在终端中输入下列命令下载 `run_alas.sh` 文件

```bash
curl -O https://raw.githubusercontent.com/Dreamry2C/MAC-arm-conda-alas/master/run_alas.sh
```

2. 根据注释修改 `run_alas.sh` 文件中的路径和环境变量配置

<details>
<summary>
或 手动创建并配置 `run_alas.sh` 文件

📌 点击本行即可展开下列内容

</summary>

1-1. 在终端执行下列代码，创建脚本文件

```bash
touch run_alas.sh
```

2-1. 编辑脚本文件

```bash
#!/bin/bash

# 最小化当前终端窗口
osascript -e 'tell application "Terminal" to set miniaturized of front window to true'

# 激活环境变量
# source ~/.zshrc

# 初始化 Conda
eval "$(conda shell.bash hook)"
# 若激活失败，请注释/删除 eval "$(conda shell.bash hook)"，后尝试使用 conda init 来初始化 Conda
# conda init

# 激活 alas 环境
conda activate alas

# 切换到 ALAS 目录
cd /Users/<yourname>/AzurLaneAutoScript
# 手动修改该行中的路径为 ALAS 目录，例：/Users/Dreamry2C/AzurLaneAutoScript 或 /Users/NEANC/Downloads/AzurLaneAutoScript

# 延迟2秒后打开测览器访问 ALAS WEB GUI
(sleep 2 && open http://127.0.0.1:22267) &
# 若不需要自动打开浏览器，请注释/删除该命令

# 运行 gui.py
python gui.py
```

</details>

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

## 附录 手动安装 Pixi

```bash
# 运行安装脚本
curl -fsSL https://pixi.sh/install.sh | bash

# 激活环境变量
source ~/.zshrc

# 验证安装
pixi --version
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

## 附录 配置 pixi.toml 文件

1. 在终端中输入下列命令为 ALAS 目录下新建名为 `pixi.toml` 的文件

```bash
touch pixi.toml
```

2. 打开文件 `pixi.toml` 并填入下列内容，后保存关闭

<details>
<summary>
📌 点击本行即可展开下列内容
</summary>

```yaml
[project]
name = "alas"
channels = ["anaconda", "conda-forge"]
platforms = ["osx-arm64"]

[dependencies]
python = "3.8.19"
av = "10.0.0"
mxnet = "1.5.1"
numpy = "1.24.4"
scipy = "1.10.1"
opencv = "4.6.0"
pillow = "10.0.1"
ffmpeg = "5.1.2"
requests = "2.31.0"
aiofiles = "22.1.0"
psutil = "5.9.3"
tqdm = "4.65.0"
pyyaml = "6.0.1"
pydantic = "1.10.12"
uvicorn = "0.17.6"
rich = "11.2.0"
cryptography = "41.0.3"

[pypi-dependencies]
adbutils = "==0.11.0"
alas-webapp = "==0.3.7.0"
apkutils2 = "==1.0.0"
cached-property = "==1.5.2"
cigam = "==0.0.3"
cnocr = "==1.2.3"
contourpy = "==1.1.1"
cycler = "==0.12.1"
decorator = "==5.1.1"
deprecated = "==1.2.14"
deprecation = "==2.1.0"
filelock = "==3.13.4"
fonttools = "==4.51.0"
gevent = "==24.2.1"
gluoncv = "==0.6.0"
greenlet = "==3.0.3"
importlib-resources = "==6.4.0"
kiwisolver = "==1.4.5"
logzero = "==1.7.0"
lxml = "==5.2.1"
matplotlib = "==3.7.5"
msgpack = "==1.0.8"
onepush = "==1.3.0"
packaging = "==20.9"
portalocker = "==2.8.2"
progress = "==1.6"
py = "==1.11.0"
pycryptodome = "==3.20.0"
pyelftools = "==0.31"
pyparsing = "==3.1.2"
pypresence = "==4.2.1"
python-dateutil = "==2.9.0.post0"
pywebio = "==1.6.2"
retry = "==0.9.2"
tornado = "6.4"
ua-parser = "==0.18.0"
uiautomator2 = "==2.16.17"
uiautomator2cache = "==0.3.0.1"
user-agents = "==2.2.0"
whichcraft = "==0.6.1"
xmltodict = "==0.13.0"
zerorpc = "==0.6.3"
zope-event = "==5.0"
zope-interface = "==6.2"
```

</details>

---

## 附录 填写依赖路径

> [!TIP]
> 若未找到对应路径，请重启终端后再试

1. 在终端逐行运行下列命令，分别查看并记录 `Git`、`Python`、`Adb` 的安装路径

```bash
# 查找 Git
which git

# 查找 Python
which python

# 查找 Adb
which adb
```

2. 打开 ALAS 目录下的 `config/deploy.yaml` 文件，找到并替换路径

```yaml
Git:
    # Filepath of git executable `git.exe`
    # [Easy installer] Use './toolkit/Git/mingw64/bin/git.exe'
    # [Other] Use you own git
    GitExecutable: /usr/bin/git
    # 把 which git 得到的地址替换这里，例如/usr/bin/git

  Python:
    # Filepath of python executable `python.exe`
    # [Easy installer] Use './toolkit/python.exe'
    # [Other] Use you own python, and its version should be 3.7.6 64bit
    PythonExecutable: python
    # 把 which python 得到的地址替换这里，例如/opt/homebrew/Caskroom/miniforge/base/envs/alas/bin/python3

  Adb:
    # Filepath of ADB executable `adb.exe`
    # [Easy installer] Use './toolkit/Lib/site-packages/adbutils/binaries/adb.exe'
    # [Other] Use you own latest ADB, but not the ADB in your emulator
    AdbExecutable: /usr/bin/adb
    # 把 which adb 得到的地址替换这里
```

---

## 附录 终端单次临时代理设置

在终端中运行即可

```bash
# <port> 为代理端口
export http_proxy="http://127.0.0.1:<port>"
export https_proxy="http://127.0.0.1:<port>"
```
