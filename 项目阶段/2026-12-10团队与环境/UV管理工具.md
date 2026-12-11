# UV包管理工具

UV是一个用Rust编写的，速度极快的Python包和项目管理器，可以直接替代pip,venv,pip-tools等工具的解决方案

- **一个超快的、兼容 `pip` 和 `pip-tools` 的包安装器**。
- **一个项目虚拟环境管理器和创建器**。
- **一个项目依赖锁文件生成器**。
- **一个快速的 `pyproject.toml` 项目脚手架生成器**。

## 一、安装

```shell
# windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# linux
curl -LsSf https://astral.sh/uv/install.sh | sh
wget -qO- https://astral.sh/uv/install.sh | sh

# 也可以使用pip安装
pip install uv
```

## 二、搭建项目

1. 创建一个新的空项目，让uv管理虚拟环境和依赖的包

   ```shell
   mkdir my_uv_pro && cd my_uv_pro
   
   # 使用uv init快速搭建
   uv init
   
   # 添加依赖
   uv add requests fastapi
   ```

   使用vscode打开项目

   pyproject.toml文件

   ```python
   [project]
   name = "my-uv-pro"
   version = "0.1.0"
   description = "Add your description here"
   readme = "README.md"
   requires-python = ">=3.8"
   dependencies = [
       "fastapi>=0.124.4",
       "requests>=2.32.4",
   ]
   ```

   UV常用命令

```python
#  列出uv支持的python版本
uv python list 
# 安装某个python版本 (3.12)
uv python install cpython3.12
# 使用特定版本python运行xxx.py
uv run -p 3.12 xxx.py
# 使用系统python或当前工程的虚拟环境运行xxx.py
uv run xxx.py
# 创建工程
uv init
# 添加依赖的包
uv add pydantic_ai
# 打印依赖树
uv tree
# 删除依赖
uv remove pydantic_ai
# 编译工程
uv build
# 生成/更新uv.lock 锁文件
uv lock
# 编译requirements.txt文件
uvpip compile
```

## 三、在已有项目中使用uv

如果已经有一个在使用requirements.txt文件，可以无缝接入

```python
# 创建虚拟环境
uv venv .venv

# 激活虚拟环境
.venv/Script/activate

# 安装所有依赖
uv pip install -r requirements.txt


# 如果项目中已有pyproject.toml
uv sync

# 从requirements.txt文件中自动构建pyproject.toml
uv add -r requirements.txt
```

## 四、与IDE配合

在pycharm或者VSCode中，只需将解释器路径指向uv创建的虚拟环境(项目目录下的/.venv)











