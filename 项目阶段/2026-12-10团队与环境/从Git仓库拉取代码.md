# 从Git仓库拉取代码

# 从Git仓库拉取代码

- 入职后的第一件事儿就是把项目组的代码从Git 仓库拉取代码，在本地跑起来

- 在本地构建虚拟环境

- 首先得有仓库的地址，拉取到本地的方法，有两种方法：

    - 使用git命令行

    - 在IDE工具中拉取

- 使用git命令拉取代码，使用git前要先设置用户名和邮箱

git config \-\-global user\.name=xxx

git config \-\-global user\.email=xxx

# 拉取完成后在本地配置虚拟环境

配置虚拟环境的几种方法

2\.1 使用Python原生的命令配置\.venv

```Shell
# 先进入项目的根目录
# 创虚拟环境
python -m venv .venv
# 激活虚拟环境
.venv/Scripts/activate.bat
# 安装这个项目所依赖的第三方的包
pip install -r requirements.txt
# 使用requirements.txt来管理我们的依赖的包，需要手动更新requirements文件
```

2\.2 使用conda来管理虚拟环境

- 安装conda的软件

- 常用conda的命令

```Shell
# conda是一个重量级的虚拟环境管理器，不单可以管理python的环境，其他语言的环境也可以管理
# 查看conda管理的虚拟环境
conda env list
# 创建指定python版本的虚拟环境
conda craete -n ai1015 python=3.13
# 激活虚拟环境
conda activate ai1015
# 在当前虚拟环境下安装依赖的包
pip install pymysql -i 国内的镜像地址
# 从requirements文件来安装
pip install -r requirements.txt
```

2\.3 使用uv管理虚拟环境

使用toml文件管理依赖包

```Markdown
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





# 作业

1. 从github 拉取代码：https://github\.com/jwjxlxl/wolin\_learn\-master\.git

2. 用三种方式创建本地虚拟环境，项目能够运行

3. uv管理的文档：[UV管理工具\.md](https://my.feishu.cn/file/JcClbNJnhoO2J9xsuR5cMnXInn8?from=from_copylink)













