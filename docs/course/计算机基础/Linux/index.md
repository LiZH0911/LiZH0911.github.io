# Linux

相关链接：

- [只学够用的 Linux：零基础最小入门教程](https://www.zouht.com/4399.html)
- [一口气速通《Linux操作系统》](https://www.bilibili.com/video/BV1zpxg6tEpU/?spm_id_from=333.1365.list.card_archive.click&vd_source=46f99c7c1ed609a31f70615a4551767f)


## 一、核心基础

---

### 1.1 **Linux 内核和发行版**

Linux 只是一个**操作系统内核**，要构建完整可用的操作系统，需要加入大量的用户空间软件，最终构建成**发行版**。

#### **1.1.1 Linux 内核**

Linux 内核由 Linus Torvalds 发起、全球开发者共同维护，持续发布新版本，并形成主线、稳定和长期支持等分支。

不同内核版本主要在硬件支持、驱动程序、性能调度、安全机制和文件系统功能等方面存在差异。

初学者和普通用户一般只需要使用发行版默认提供的内核，**不必在入门阶段研究内核版本和分支**。

#### **1.1.2 Linux 发行版**

不同 Linux 发行版就像不同厂商定制的 Android 系统：底层核心相近，但预装软件、管理工具、更新策略、默认配置和目标用途有所不同：

| | 各种 Linux 发行版的区别 | 各种 Android 定制系统的区别 |
| :--- | :--- | :--- |
| **预装软件与<br>默认服务** | 默认附带的工具和服务不同，例如 SSH、网络工具、编辑器、日志工具 | 默认安装的系统应用不同，例如浏览器、文件管理器、相册、手机管家 |
| **软件安装渠道** | 使用不同的软件仓库和包管理器，如 apt、dnf、pacman、opkg | 使用不同的应用商店，如 Google Play、小米应用商店、华为应用市场 |
| **更新方式** | 有固定版本、长期支持、滚动更新等模式 | 不同厂商的更新频率、支持年限和推送方式不同 |
| **目标用途** | Debian、Ubuntu Server 面向通用服务器；Alpine 面向容器；OpenWrt 面向路由器；Rocky Linux 面向企业服务器 | 有的强调原生体验，有的强调拍照、游戏、办公或设备互联 |

**Ubuntu** 是目前最流行、知名度最高的 Linux 发行版，其沉淀的资料最多，便于新手学习与排错。

各发行版基础知识和常用软件相通，切换学习成本通常不高，后期可按需选择。

---

### 1.2 **Shell 和命令**

* 图形化操作系统（如 Windows、macOS）大多通过**图形操作界面（GUI）**操作
* Linux 大多通过**命令行界面（CLI）**操作。在命令行界面中，用户不再用鼠标单击按钮，而是输入命令告诉计算机要做什么，计算机执行后返回结果。

#### **1.2.1 Shell 的基本交互**

用户输入的命令由 **Shell（命令解释器）**负责解析，并由它直接执行或调用相应程序执行。

Ubuntu 默认 的 Linux Shell 是 `bash`

**（1）命令解释器的交互方式**

`bash` 等待用户输入命令时会显示**命令提示符（Command Prompt）**。包含：

- **当前用户名**
- **计算机名**
- **当前工作目录**。

![命令提示符结构.png](images%2F%E5%91%BD%E4%BB%A4%E6%8F%90%E7%A4%BA%E7%AC%A6%E7%BB%93%E6%9E%84.png)

**Shell 交互示例**：在终端里键入 `echo` 命令，将后面的内容输出到终端：

```bash
lzh@lzh123456:~$ echo hello world
hello world
```

**（2）执行耗时的命令**

默认情况下 Shell 会等待当前在前台运行的命令结束，才会准备接受下一条命令的输入。

例如：`sleep 3` 命令：“干等” 3 秒

**（3）中断运行中的命令**：**<kbd>Ctrl</kbd> + <kbd>C</kbd>**

#### **1.2.2 命令的基本结构**

```bash
命令名称 [命令参数]...
```

* **命令名称**指定调用的命令，**区分大小写**
* **命令参数**控制具体的调用行为、提供数据，命令参数**可以有多个**
* 命令名称和每个命令参数之间用**空格隔开**，空格的数量不限

#### **1.2.3 命令参数的类型**

命令参数按**语法**大致分为：

| 类型 | 作用 | 语法结构 | 示例 |
| :--- | :--- | :--- | :--- |
| 不带值的短参数 | 一般作为开关使用 | `-[参数名]` | `-a` |
| 不带值的长参数 | 一般作为开关使用 | `--[参数名]` | `--all` |
| 带值的短参数 | 用来传递具体的参数值 | `-[参数名] [参数值]` | `-n 10` |
| 带值的长参数 | 用来传递具体的参数值 | `--[参数名]=[参数值]` | `--size=10MB` |
| 位置参数 | 用于传递具体的操作对象 | `[操作对象] ...` | `sample.txt` |


#### **1.2.4 高效地键入命令**

**（1）导航历史命令**

* **<kbd>↑</kbd>** 和 **<kbd>↓</kbd>**：**导航历史命令**

**（2）TAB 键补全**

* **<kbd>TAB</kbd>**：**自动补全**。
    * 通常可以补全**命令名称**和**文件路径**
    * 如果系统为对应命令提供了专门的补全支持，还可以补全**命令参数**
    * 如果当前输入存在多个候选项，例如以 `/usr/l` 开头的路径有两个，可以连续按两次 **<kbd>TAB</kbd>** 键，终端就会列出所有候选项。继续输入几个字符，消除歧义后，再按 **<kbd>TAB</kbd>** 键即可完成补全。

**（3）光标导航**

* **<kbd>Home</kbd>**：光标移动到命令头
* **<kbd>End</kbd>**：光标移动到命令尾
* **<kbd>Ctrl</kbd> + <kbd>←</kbd>**：光标向左移动一个单词，是否可用取决于终端是否支持
* **<kbd>Ctrl</kbd> + <kbd>→</kbd>**：光标向右移动一个单词，是否可用取决于终端是否支持

**（4）复制粘贴**

* **<kbd>Ctrl</kbd> + <kbd>Insert</kbd>**：复制选中的文字
* **<kbd>Shift</kbd> + <kbd>Insert</kbd>**：粘贴文字

**（5）清屏**

* **<kbd>Ctrl</kbd> + <kbd>L</kbd>** 或 `clear` 命令

#### **1.2.5 获取命令的文档**

通常，`--help` 可获取命令文档。 例如，`ls --help` 获取 `ls` 命令的文档

另外，很多命令还会提供详细手册（manual），使用 `man 命令名` 查看。

---

### 1.3 **目录、文件和路径**

#### **1.3.1 Linux 目录结构**

Linux 与 Windows 目录结构的重要区别：

| | Linux | Windows |
| :--- | :--- | :--- |
| 目录分隔符 | 正斜杠 `/` | 反斜杠 `\` |
| 根目录 | 目录树仅有一个根节点 `/` | 每个盘符都有独立的根目录，如 `C:\`、`D:\` |
| 大小写敏感 | 通常区分大小写，`File.txt` 和 `file.txt` 是两个文件 | 默认不区分大小写，二者通常视为同一文件 |

**Linux 的目录树**：

![Linux 的目录树示例.png](images%2FLinux%20%E7%9A%84%E7%9B%AE%E5%BD%95%E6%A0%91%E7%A4%BA%E4%BE%8B.png)

- 用户的家目录在 `/home/<用户名>` 下，在家目录进行操作一般不会影响系统。

**Windows 的目录树**：

![Windows 的目录树示例.png](images%2FWindows%20%E7%9A%84%E7%9B%AE%E5%BD%95%E6%A0%91%E7%A4%BA%E4%BE%8B.png)


#### **1.3.2 路径**

* **绝对路径**：必须以根目录 `/` 开头
* **相对路径**：不能以 `/` 开头
    * `.` ：当前工作目录
    * `..` ：当前工作目录的上一层，
* 特殊路径 `~`：用户家目录 `/home/<用户名>`

#### **1.3.3 切换与查看目录：cd / ls / pwd**

要在 Linux 目录树中移动，核心命令是 `cd`，另外 `ls` 和 `pwd` 命令可以起辅助作用。

**（1）`cd` 命令：切换工作目录（change directory）**

* **核心参数**：
    * 位置参数：想切换的目标目录，若不传则切换到家目录
* 特殊调用方式 `cd -`：回到上一次所在的目录

**（2）`ls` 命令：打印指定目录下的内容（list）**

* **核心参数**：
    * 位置参数：想打印的目标目录，不传则打印当前工作目录
    * `-a`：打印隐藏内容（即 `.` 开头的对象）
    * `-l`：以详细列表形式打印
    * `-F`：在文件名后显示类别指示符
    * `-h`：以更直观的方式显示文件大小

> Linux 中以 `.` 开头的文件或目录叫隐藏文件或目录，如 `.cache`、`.config`、`.gitignore` 等。
> 
> 在绝大多数现代的 Linux 发行版（如 Ubuntu, Debian, CentOS）中，系统在 `~/.bashrc` 文件中默认设置了别名（Alias）：`alias ll='ls -alF'`
> 此时 `ll` 命令等价于 `ls -alF`

```bash
lzh@lzh123456:~$ alias ll
alias ll='ls -alF'
lzh@lzh123456:~$ type ll
ll is aliased to `ls -alF'
```

**（3）`pwd` 命令：打印当前工作目录（print working directory）**

#### **1.3.4 查看与运行文件：cat**

**（1）`cat` 命令：查看文件内容（concatenate）**

* 用途：查看文件、连接文件
* 核心参数：
    * 位置参数：文件路径，传多个则把多个文件依次连接起来并输出

> 不要用 `cat` 打开超大的文件：`cat` 会把整个文件完整地输出在终端，如果文件太大可能会把终端卡住，可按 Ctrl + C 中断 
> 
> 不要用 `cat` 打开二进制、图片、压缩包等非纯文本：`cat` 不会识别文件格式，因此只会输出原始数据乱码

**（2）运行文件**

如果有些文件是二进制文件（可执行程序）或者脚本文件，并且有执行权限（在 1.8.4 节会介绍），那么它是可以**通过 Shell 调用**运行的。

直接**指定路径**来运行，例如：

```bash
# 假设调用的文件都存在
./main
./run.sh
/data/my-program
/opt/my-script.sh
# 参数根据具体的程序传递即可
./my-app --host 0.0.0.0 --port 8000
/data/main --config /data/config.json
```

#### **1.3.5 新建目录和文件：mkdir / touch**

**（1）`mkdir`命令：新建目录（make directory）**

* **核心参数**：
    * 位置参数：新建目录的路径，可以传多个，一次性新建多个目录
    * `-p`：父目录不存在时一并创建，可用于一次性新建多级目录

```bash
# 若当前工作目录为 /home/chriskim
mkdir test       # 新建 /home/chriskim/test/
mkdir /data/docs # 新建 /data/docs/
mkdir a b c      # 新建 /home/chriskim/a/, /home/chriskim/b/,   /home/chriskim/c/
mkdir -p x/y/z   # 新建 /home/chriskim/x/, /home/chriskim/x/y/, /home/chriskim/x/y/z/
```

**（2）`touch`命令：新建文件**

```bash
find [起始目录] [查找条件]
```

* 核心参数：
    * 位置参数：新建文件的路径，可以传多个，一次性新建多个文件

#### **1.3.6 查找文件和目录：find**

**`find`命令：查找文件和目录**

```bash
find [起始目录] [查找条件]
```

* 核心参数：
    * 位置参数：起始目录的路径
    * **查找条件**：
        * `-name <名称>`：按照名称查找，区分大小写
        * `-iname <名称>`：按照名称查找，不区分大小写
        * `-type <类型>`：只查找指定类型的对象
            * `-type f`：只查找普通文件
            * `-type d`：只查找目录
        * `-maxdepth <n>`：最多向下查找 n 层目录

`find` 会从指定的目录开始，递归检查其中的文件和子目录。



```bash
# 在当前目录及其子目录中查找 config.json
find . -name "config.json"
# 在家目录及其子目录中查找所有 .txt 文件
find ~ -name "*.txt"
# 不区分大小写查找所有名称以 readme 开头的对象
find . -iname "readme*"
# 在 /data 中只查找名为 checkpoints 的目录
find /data -type d -name "checkpoints"
# 在 /data 中只查找 .pt 文件
find /data -type f -name "*.pt"
# 只查找当前目录及其下一层，不再继续深入
find . -maxdepth 1 -name "*.txt"
```

---

### 1.4 **复制、移动和重命名**

#### **1.4.1 复制对象（文件、目录）：cp**

**`cp`命令：复制对象（copy）**

* **核心参数**：
    * 位置参数 1：源对象路径
    * 位置参数 2：目标路径
    * `-r`：是否递归复制（复制目录时使用）

`cp` 命令的行为与目标对象是否已经存在有关。若目标对象已经存在：

* 文件 → 已存在目录：把文件复制到目标目录**里面**
* 目录 → 已存在目录：把目录复制到目标目录**里面**
* 文件 → 已存在文件：用文件内容覆盖目标文件（**不可恢复**！！！）
* 目录 → 已存在文件：报错，无效操作

```bash
# 如果目标对象路径存在（/data 目录和 exist.txt 都存在）
cp file.txt /data         # 将 file.txt 复制为 /data/file.txt
cp -r dir /data           # 将 dir/ 目录复制为 /data/dir/
cp file.txt exist.txt     # 用 file.txt 的内容覆盖 exist.txt
cp -r dir exist.txt       # 报错！无效操作
```

#### **1.4.2 移动和重命名对象：mv**

**`mv`命令：移动和重命名对象（move）**

* **核心参数**：
    * 位置参数 1：源对象路径
    * 位置参数 2：目标路径

在 Linux 中，重命名也可以理解为一种移动：对象仍然位于原来的目录中，只是移动到了一个新的名称。

```bash
# 如果目标对象路径存在（/data 目录和 exist.txt 文件都存在）
mv file.txt /data         # 将 file.txt 移动为 /data/file.txt
mv dir /data              # 将 dir/ 目录移动为 /data/dir/
mv file.txt exist.txt     # 用 file.txt 覆盖 exist.txt
mv dir exist.txt          # 报错！不能用目录替换普通文件
```

---

### 1.5 **删除对象：rm**

**`rm`命令：删除对象（remove）**

* **核心参数**：
    * 位置参数：想删除的文件或目录路径，传多个则同时删除
    * `-i`：每次删除前询问用户
    * `-I`：在较危险情况下询问用户（递归删除目录，或一次删除超过三个操作对象时，在执行前统一询问一次）
    * `-f`：强制删除，不询问用户，操作对象不存在时不报错
    * `-d`：删除空目录
    * `-r`：递归删除目录

> `rm` 删除的对象不会进入“回收站”，因此删除对象时一定要小心谨慎!

**`rmdir`命令：删除空目录（remove directory）**

* **核心参数**：
    * 位置参数：想删除的空目录，传多个则同时删除


---

### 1.6 **查看和编辑**

#### **1.6.1 分页查看文本：less**

**`less`命令：分页查看文本（less）**

- **核心参数**：
    - 位置参数：想看的文件的路径
    - `+行号`：从指定行开始显示
    - `+/字符串`：第一次匹配的位置开始显示
    - `-N`：显示行号
    - `-S`：长行不断行，可左右滚动
- **快捷键**：
    - <kbd>Space</kbd>：下一屏
    - <kbd>↓</kbd> 或 <kbd>Enter</kbd>：下一行
    - <kbd>↑</kbd>：上一行
    - <kbd>←</kbd>：向左滚动长行，通常配合 `-S` 使用
    - <kbd>→</kbd>：向右滚动长行，通常配合 `-S` 使用
    - <kbd>q</kbd>：退出

```bash
less -NS access.log
```

#### **1.6.2 查看文本头尾：head / tail**

**`head`命令：查看文本头（head）**

- **核心参数**：
    - 位置参数：想看的文件的路径
    - `-n 行数`：显示头部指定行数，默认 10 行

```bash
head access.log        # 打印出文件前 10 行
head -n 100 access.log # 打印出文件前 100 行
```

**`tail`命令：查看文本尾（tail）**

- **核心参数**：
    - 位置参数：想看的文件的路径
    - `-n 行数`：显示尾部指定行数，默认 10 行
    - `-f`：持续跟踪文件尾部，若有增多则打印（适合跟踪日志）

```bash
tail access.log        # 打印出文件尾 10 行
tail -n 100 access.log # 打印出文件尾 100 行
tail -f access.log     # 打印出文件尾 10 行，然后持续跟踪文件尾部，若有增多则打印
```

#### **1.6.3 文本编辑器 vim / nano**

上面介绍的都是比较抽象的非交互式文本查看和编辑，实际上 Linux 上也有命令行形式的交互式编辑器，

下面将会介绍两款编辑器叫做 `vim` 和 `nano`。前者上手难度较高但最普遍，几乎所有 Linux 发行版都内置；后者上手难度较低，但可能不内置，要手动安装。

（1）`vim` 编辑器

- **普通模式：打开文件**

`vim [待编辑文件路径]` 打开想要编辑的文件。

`vim` 编辑器有 3 个主要模式，打开文件后默认进入的是普通模式：

| 模式 | 主要用途 | 进入方式 |
| :--- | :--- | :--- |
| 普通模式 (Normal) | 移动光标、删除、复制、粘贴等 | 启动后默认进入；按 <kbd>ESC</kbd> 返回 |
| 插入模式 (Insert) | 输入和修改文本 | 普通模式下按 <kbd>i</kbd> |
| 命令模式 (Command-line) | 保存、退出、查找、替换等 | 普通模式下输入 `:` （即 <kbd>SHIFT</kbd> + <kbd>;</kbd>） |

- **插入模式：编辑文件**

在普通模式下，并不能输入和修改文本，需要先按 **<kbd>i</kbd>** 进入插入模式，此时左下角显示 `--INSERT--`。

进入插入模式后就是熟悉的编辑方式了，键盘输入文本，回车换行，方向键和 **<kbd>HOME</kbd>*** *<kbd>END</kbd>** 移动光标位置。

- **命令模式：保存文件和退出**

当完成编辑后，按 **<kbd>ESC</kbd>** 键退出到普通模式，此时左下角 `-- INSERT --` 消失。

然后输入英文冒号 `:` （即 **<kbd>SHIFT</kbd>** + **<kbd>;</kbd>**）进入**命令模式**，此时左下角出现冒号开头的命令键入框。与保存文件相关的命令如下：

* `:w`：保存不退出
* `:wq`：保存并退出 **（最常用）**
* `:q`：退出，文件有未保存修改时会拒绝
* `:q!`：强制退出，文件有未保存修改时丢弃

**其他常用功能**

1. 在普通模式，输入 `/字符串` 来搜索指定字符串。
2. 然后进入命令模式，使用以下命令开启和跳转行号：
     - `:set number`：开启行号显示
     - `:行号`：跳转到指定行号

（2）`nano` 编辑器

---

### 1.7 **特殊符号**

在 Linux 命令行中，有许多符号有特殊的功能，本节将会介绍最核心的几个功能：

- **通配符**：用一个模式同时匹配多个符合条件的文件或目录。
- **重定向**：改变命令输入或输出的来源和去向。
- **命令连接**：把多个命令组合起来执行。
- **变量**：声明变量来临时储存数据，便于数据复用。
- **引号**：将一段内容作为整体，并控制其中某些特殊内容是否被解释。
- **转义**：让原本具有特殊作用的字符变成普通字符。

#### **1.7.1 通配符**

- `*`：匹配任意数量的任意字符，包括零个字符
- `?`：匹配任意一个字符
- `[...]`：匹配方括号中指定的任意一个字符

#### **1.7.2 重定向**

重定向用于改变命令从哪里读取输入，以及把输出发送到哪里。

- 重定向输入：
    - `<`：从文件中读取**标准输入 (stdin)**
- 重定向输出：
    - `>`：将**标准输出 (stdout)** 写入文件，原有内容会被覆盖
    - `>>`：将**标准输出 (stdout)** 追加到文件末尾
    - `2>`：将**标准错误 (stderr)** 写入文件，原有内容会被覆盖
    - `2>>`：将**标准错误 (stderr)** 追加到文件末尾

**(1) 重定向输入**

用以下 Python 程序 `mul.py` 举例：

```python
a = int(input())
b = int(input())
print(a * b)
```

另有一个文件 `input.txt` 内容如下：

```text
8
9
```

通过命令 `python3 mul.py < input.txt` 直接将文件 `input.txt` 内容发送给程序 `mul.py`，此时程序就不会等待用户输入，而是直接输出结果：

```text
72
```

**(2) 重定向输出**

用以下 Python 程序 `test.py` 举例，它首先正常输出消息到标准输出，然后会由于 `assert False` 崩溃：

```python
print("this is a message to stdout")
assert False, "this is a message to stderr"
```

Shell 中，标准输出和标准错误都会打印到终端上，所以我们用 `python3 test.py` 运行时，会看到第一行是正常输出，后面全是报错。

然后我们通过命令 `python3 test.py > output.txt 2> error.txt` 将输出内容导出到文件时，此时**终端里就不会显示任何消息了**。

但是查看生成的 `output.txt` 和 `error.txt` 两个文件，可以发现内容分别为：

```text
this is a message to stdout
```

```text
Traceback (most recent call last):
  File "/home/chriskim/test.py", line 2, in <module>
    assert False, "this is a message to stderr"
    ^^^^^^
AssertionError: this is a message to stderr
```

#### **1.7.3 命令连接**

命令连接用于将多个命令组合在一起执行。Shell 中最常用的命令连接符号有：

- 连续执行：
    - `;` ：依次执行多个命令
    - `&&` ：前一个命令执行成功时，才执行后一个命令
    - `||` ：前一个命令执行失败时，才执行后一个命令
- 管道符号：
    - `|` ：将前一个命令的**标准输出（stdout）**连接到后一个命令的**标准输入（stdin）**

**（1）连续执行**

三种连续执行符号都是从左到右执行命令，只不过通过成功和失败（返回码）来控制是否执行。直接举例说明：

```bash
# 从左到右依次执行，不管成功或者失败
mkdir test; cd test; touch hello.txt

# 从左到右依次执行，只有成功才继续，无论在哪失败执行链就会断开
mkdir test && cd test && touch hello.txt

# 前一个命令失败后才会执行后面的命令
cd non-exist-dir || echo "无法进入目录"
```

**（2）管道符号**

管道符号把前面一个命令的**输出**连接到后面一个命令的**输入**，因此通过管道符号能完成更复杂的事情。例如：

- `ll | head -n 50` ：使用 `ll` 列出目录并只看前 50 行
- `cat access.log | head -n 50 | tail -n 25` ：查看 `access.log` 的第 26~50 行

需要注意的是，管道符号**并不是**前面一个命令全部处理完后下一个命令才开始处理。相反的，所有命令同时启动，只要上一个命令有了输出就会交给下一个命令，**像流水线一样**。因此，管道符号若中间的命令报错退出，也不会停止后续的命令，只是后续命令再也收不到输入了。

**（3）优先级**

连接符的优先级为 `|` > `&&` = `||` > `;`。

#### **1.7.4 变量**

使用变量临时储存数据，便于数据复用。Shell 中与变量最常见的写法有：

- `=`：为变量赋值
- `$变量名` 或 `${变量名}`：读取变量的值

**（1）设置变量**

直接使用 `变量名=值` 创建变量，例如：`os=linux`

> 注意：
> 
> `=` 两侧**不能随意添加空格**！`os = linux` 表示执行名为 `os` 的命令，并将 `=` 和 `linux` 作为参数！ 
> 
> 变量名通常由**字母、数字和下划线**组成，但**不能以数字开头**。

**（2）读取变量**

在变量名前添加 `$` 即可读取变量的值，例如：

- `echo $os` 或 `echo ${os}` 打印刚才设定的值 `linux`
- `echo ${os}system` 输出 `linuxsystem` 这样连起来的字符串。

需要注意只有读取需要加 `$` 符号，赋值（和后面的删除）都不需要。

**（3）删除变量**

使用 `unset` 可以删除变量，如 `unset os`。

#### **1.7.5 引号**

引号用于将一段内容作为一个整体，并控制 Shell 是否继续解释其中的特殊字符。Shell 中最常用的引号有：

- `''`：单引号，其中的内容基本都按普通字符处理
- `""`：双引号，其中的大部分内容按普通字符处理，但变量等仍然可以展开

例如如果有一个目录名称叫 `My File`，它包含空格，直接打 `cd My File` 的话，目录名就被空格分开了导致无法正常进入，此时用引号扩起 `cd 'My File'` 就能正常进入了。

**（1）单引号**

单引号中的内容基本都按普通字符处理。

以下命令单引号中的特殊字符都会**原样解释**：

- `echo '*.txt'`：直接输出字符串 `*.txt` 而不是匹配的内容
- `echo 'this is ${os} system'`：直接输出字符串 `this is ${os} system` 而不是变量内容

**（2）双引号**

双引号中的内容大多都按普通字符处理，但是变量会被正常展开。

以下命令双引号中的特殊字符都会**原样解释**：

- `echo "*.txt"`：直接输出字符串 `*.txt` 而不是匹配的内容
- `echo "<>|*?"`：直接输出字符串 `<>|*?`

但是双引号中的变量会被**正常展开**：

- `echo "$os"`：输出变量的值 `linux`
- `echo "this is ${os} system"`：输出字符串 `this is linux system`

在实际使用中，建议永远将变量**双引号扩起**。看到下面的例子：

```bash
path="/home/chriskim/project data/test project"
rm -rf $path
# 执行上一行命令后，Shell 将会展开变量，变成
rm -rf /home/chriskim/project data/test project
# 此时路径已经被空格裂开了，rm 会尝试删除掉 /home/chriskim/project 和 ./data/test 和 ./project，假如正好有这些文件，那就是非常恐怖的误删失误了

# 如果将变量双引号扩起，就能避免该问题
rm -rf "$path"
# 此时路径仍然作为一个整体来执行
rm -rf "/home/chriskim/project data/test project"
```

#### **1.7.6 转义**

想在命令里用特殊符号的字面意思，可以用反斜杠 `\` 转义。

> 引号也能起到转义的作用。

例如我们想创建一个名为 `*.txt` 的文件，就可以使用 `touch \*.txt`，要删除它使用 `rm \*.txt`（如果掉了转义符，那就会把目录下所有 `.txt` 文件删除）。

空格也是可以转义的，例如如果想创建一个带空格的目录，也可以这样写命令 `mkdir My\ File`

---

### 1.8 **用户和权限**

#### **1.8.1 用户和用户组**

在 Linux 中，每个用户都有自己的**用户名**，同时还会对应一个唯一的 **UID（User ID）**。例如，普通用户可能叫 `chriskim`，而 `root` 用户的 UID 固定为 `0`。

Linux 还有**用户组（group）**：把多个用户归为一组，从而方便统一分配权限。

- 每个用户默认属于同名用户组，也可以添加更多其他用户组。
- 用户组同样有自己的 **GID（Group ID）**。

**查询命令**：

- `whoami`：查询当前用户的**用户名**
- `id`：查询当前用户的**完整信息**
- `groups`：查询当前用户所属的**用户组**

```bash
lzh@lzh123456:~$ whoami
lzh
lzh@lzh123456:~$ id
uid=1000(lzh) gid=1000(lzh) groups=1000(lzh),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),114(netdev)
lzh@lzh123456:~$ groups
lzh adm dialout cdrom floppy sudo audio dip video plugdev netdev
```

其他用户相关的常用命令：

* **命令：** `passwd` （意为 password）
* **用途：** 修改用户密码
* **核心参数：**
    * 位置参数：留空则默认修改自己密码，给定用户名则修改其他用户的密码（改别人密码要权限）

* **命令：** `su` （意为 switch user）
* **用途：** 切换用户，需要目标用户的密码才能切换（超级用户可直接切换）
* **核心参数：**
    * 位置参数：想要切换的目标用户名
    * `-` 或 `-l` ：以登录 Shell 的方式切换

#### **1.8.2 root 和 sudo**

Linux 中有一个特殊用户叫做 `root`，也称为**超级用户（superuser）**。

- `root` 拥有系统中的最高权限，几乎可以读取、修改和删除所有文件，也可以修改系统配置、安装软件以及管理其他用户。
- `root` 用户的 UID 固定为 `0`。

为了安全，一般来说我们都使用普通用户来操作系统，仅在需要时才临时提权到 `root`，此时就需要 `sudo` 命令。

使用 `sudo` 命令需要输入当前用户的密码

* **命令：** `sudo` （意为 superuser do）
* **用途：** 提权到超级用户来执行
* **前提：** 需要当前用户有 `sudo` 权限（通过配置文件赋予）
* **核心参数：**
    * 位置参数：待执行的命令
    * `-i`：直接进入 `root` 的 Shell

例如，要在 `/` 下创建新目录 `mkdir /test`，普通用户显示权限不足（Permission denied）：

```bash
lzh@lzh123456:~$ mkdir /test
mkdir: cannot create directory ‘/test’: Permission denied
```

此时可以使用 `sudo mkdir /test` ，让 `root` 用户帮你执行 `mkdir /test` 命令。

如果要执行的操作比较复杂，可以用 `sudo -i` 直接切换到 `root` 的 Shell，这样就相当于成为了 `root` 用户。要返回普通用户，使用 `exit` 退出即可。

```bash
lzh@lzh123456:~$ sudo -i
[sudo] password for lzh:
root@lzh123456:~# exit
logout
lzh@lzh123456:~$
```

#### **1.8.3 对象的所有者和所属组**

Linux 中，每个对象都有一个**所有者（owner）**和一个所属组**（group）**。系统会结合它们和文件的权限设置，判断不同用户能否读取、修改或执行这个文件。

**（1）`ls -l` 命令（或 `ll` 别名）：查看对象的所有者和用户组**

* 第四列：文件的所有者（所属用户）
* 第五列：文件的所属组

```bash
lzh@lzh123456:~$ ll
total 64
drwxr-xr-x 9 lzh  lzh  4096 Nov 29 17:52 ./
drwxr-xr-x 3 root root 4096 Dec 16  2024 ../
-rw------- 1 lzh  lzh   328 Nov 21 21:14 .bash_history
-rw-r--r-- 1 lzh  lzh   220 Dec 16  2024 .bash_logout
-rw-r--r-- 1 lzh  lzh  3771 Dec 16  2024 .bashrc
drwxr-xr-x 4 lzh  lzh  4096 Dec 16  2024 .cache/
drwx------ 3 lzh  lzh  4096 Dec 20  2024 .config/
drwxr-xr-x 3 lzh  lzh  4096 Dec 16  2024 .dotnet/
drwx------ 3 lzh  lzh  4096 Dec 16  2024 .gnupg/
-rw-r--r-- 1 lzh  lzh   807 Dec 16  2024 .profile
-rw-r--r-- 1 lzh  lzh     0 Dec 20  2024 .sudo_as_admin_successful
-rw------- 1 lzh  lzh   953 Nov 29 17:52 .viminfo
drwxr-xr-x 3 lzh  lzh  4096 Dec 20  2024 .vscode-remote-containers/
drwxr-xr-x 5 lzh  lzh  4096 Dec 16  2024 .vscode-server/
-rw-r--r-- 1 lzh  lzh   183 Dec 20  2024 .wget-hsts
drwxr-xr-x 2 lzh  lzh  4096 Nov 29 17:14 test/
-rw-r--r-- 1 lzh  lzh    14 Nov 29 17:52 test.txt
```


**（2）`chown`命令：修改对象的所有者和用户组（change owner）**

* **核心参数：**
    * 位置参数 1：目标值，格式为 `所有者:用户组`，用户组可省略，省略时代表不修改
    * 位置参数 2：待修改的对象路径
    * `-R`：递归修改目录内的对象

示例：

```bash
chown alice test.txt        # 将 test.txt 的所有者改为 alice，所属组不改
chown alice:stu test.txt    # 将 test.txt 的所有者改为 alice，所属组改为 stu 组
chown :stu test.txt         # 将 test.txt 的所有者不改，所属组改为 stu 组
chown alice dir/            # 将 dir/ 的所有者改为 alice，所属组不改
chown -R alice dir/         # 将 dir/ 以及里面的所有内容的所有者改为 alice，所属组不改
chown -R alice:stu dir/     # 将 dir/ 以及里面的所有内容的所有者改为 alice，所属组改为 stu 组
```


#### **1.8.4 对象的权限**

**（1）`ls -l` 命令（或 `ll` 别名）：查看对象的权限**

* 第一列：文件的权限

格式：

```
-rwxrwxrwx
││  │  │
││  │  └─ 7~9位：其他用户（others）的权限
││  └──── 4~6位：所属组（group）的权限
│└─────── 1~3位：所有者（user）的权限
└──────── 第0位：文件类型，-为普通文件，d为目录
```

其中，代表权限的最小单位是形为 `rwx` 的三位字符串，含义如下：

* `r`：读取（read）
* `w`：写入（write）
* `x`：执行（execute）
* `-`：没有对应权限

**（2）对象权限的含义**

对于文件和目录，对象权限的含义是不同的。对于文件：

* `r`：能否读取该文件内容
* `w`：能否修改该文件内容
* `x`：能否运行该文件

对于目录：

* `r`：是否能列出该目录下的内容
* `w`：是否能修改目录中的对象列表，例如创建、删除和重命名对象（和对象内容无关）
* `x`：是否能进入该目录

> 目录一定要有 `x` 权限才可以进入，多层目录只要其中有一层目录没有 `x` 就会导致进不去：例如 `/a/b/c` 如果 `b` 目录没有 `x` 权限，那么 `c` 目录都是进不去的。

**（3）`chmod`命令：修改对象的权限（change mode）**

* **核心参数：**
  * 位置参数 1：**权限目标值**
  * 位置参数 2：**待修改的对象路径**
  * `-R`：递归修改目录内的对象

**权限目标值**格式主要分为数字形式和字母形式。

**数字形式**适合**一次性指定完整的权限**：将每一个形为 `rwx` 的三位字符串看作一个二进制数字，有该权限则为 `1`，没有对应权限则为 `0`，那么每种权限组合都对应一个二进制数字，也对应一个十进制数字：

| 权限 | 二进制 | 八进制/十进制 |
| :--- | :--- |:--------|
| `---` | 000 | 0       |
| `--x` | 001 | 1       |
| `-w-` | 010 | 2       |
| `-wx` | 011 | 3       |
| `r--` | 100 | 4       |
| `r-x` | 101 | 5       |
| `rw-` | 110 | 6       |
| `rwx` | 111 | 7       |

例如：

* `rwxrwxrwx` : 777
* `rwxr-xr-x` : 755
* `rw-r--r--` : 644
* `rw-------` : 600

通过该格式修改对象权限的示例：

```bash
chmod 777 dir/    # 将 dir/ 权限设为 rwxrwxrwx
chmod 755 -R dir/ # 将 dir/ 和里面所有内容的权限设为 rwxr-xr-x
chmod 644 a.md    # 将 a.md 权限设为 rw-r--r--
chmod 600 privkey # 将 privkey 权限设为 rw-------
```

**字母形式**适合**对权限进行增减**

1. 要修改权限的用户类型：
     * `u`：所有者
     * `g`：所属组
     * `o`：其他用户
     * `a`：所有用户
2. 操作类型：
     * `+`：增加权限
     * `-`：移除权限
     * `=`：直接设置为指定权限
3. 权限：
     * `r`：读取
     * `w`：写入
     * `x`：执行

通过该格式修改对象权限的示例：

```bash
chmod u+x main            # 给 main 添加所有者的 x 权限
chmod a-x main            # 给 main 移除任何人的 x 权限
chmod u=rwx,g=rw,o=rw main # 给 main 设置为 rwxrw-rw- 权限
```

**（4）常用对象权限**

对于 8\*8\*8=512 种对象权限组合，常用的权限组合很少，下面介绍 5 种最常用的几种组合：

| 权限组合 | 八进制 | 常用场景 |
| :--- | :--- | :--- |
| `rwxrwxrwx` | 777 | 大门敞开，非常危险但方便 |
| `rwxr-xr-x` | 755 | 普通目录或可执行文件 |
| `rwx------` | 700 | 私密目录 |
| `rw-r--r--` | 644 | 普通文件 |
| `rw-------` | 600 | 私密文件 |

---

### 1.9 **软件包管理**

在 Windows 中，我们通常会前往软件官网下载安装程序，再手动完成安装和卸载。

而在 Linux 中，更常见的方式是通过**软件包管理器**统一管理软件，当然也可以选择手动安装。

Ubuntu 的**软件包格式**为 `.deb`，默认**软件包管理命令**是 `apt`。

通过 `apt`，我们可以从软件包仓库中**搜索**、**下载**、**安装**、**升级**和**卸载**软件，同时自动处理软件之间的依赖关系。

#### **1.9.1 软件包仓库和配置镜像**

Ubuntu 的软件存放在统一的**软件包仓库**中。

由于 Ubuntu 官方的软件包服务器可能距离我们较远，因此实际使用时经常会使用镜像（如果你有魔法那就无所谓了）。
镜像服务器会同步官方软件包仓库中的内容，并部署在不同地区，从而提高软件下载速度。在中国大陆常用的镜像有：

* 清华大学镜像站：[https://mirrors.tuna.tsinghua.edu.cn/](https://mirrors.tuna.tsinghua.edu.cn/)
* 南京大学镜像站：[https://mirror.nju.edu.cn/](https://mirrors.tuna.tsinghua.edu.cn/)
* 校园网联合镜像站：[https://mirrors.cernet.edu.cn/](https://mirrors.tuna.tsinghua.edu.cn/)
* 阿里云镜像站：[https://developer.aliyun.com/mirror/](https://mirrors.tuna.tsinghua.edu.cn/)

**配置镜像站的方式**

当前正处于 Ubuntu 镜像配置文件新老交替的时期，因此当前有两种配置文件的格式同时在使用。我们先介绍最新的配置格式（DEB822 格式），从 Ubuntu 24.04 LTS 开始将会使用这种配置格式。

**（1）新版配置格式（DEB822 格式）**

新版软件包仓库配置文件位置在：`/etc/apt/sources.list.d/ubuntu.sources`

使用文件编辑器（例如 vim、nano）打开它，删除其中的内容后粘贴新配置即可。

替换内容一般在各大镜像站的文档里会帮忙写好。选好对应的 Ubuntu 版本后，复制镜像站提供的配置文件即可。

当然，在修改软件源时，建议把原始软件源配置文件复制备份一份为 `ubuntu.sources.bak`，以备不时之需。

**（2）传统格式**

传统格式软件包仓库配置文件位置在：`/etc/apt/sources.list`


#### **1.9.2 安装软件包**

**（1）刷新软件包列表**

Ubuntu 会在本地保存一份软件包索引，其中记录了软件仓库中有哪些软件包、对应版本以及依赖关系等信息。因此为了每次能找到最新的软件包，在安装前首先要刷新一次软件包列表，使用以下命令：

```bash
sudo apt update
```

**（2）安装软件包**

```bash
sudo apt install curl           # 安装 curl 软件包，需要手动确认
sudo apt install curl -y        # 安装 curl 软件包，无需确认
sudo apt install curl wget htop # 安装 curl wget htop 软件包，需要手动确认
```

**（3）搜索软件包**

例如我们想安装 `openjdk`，但不知道具体有哪些版本，软件包叫什么，就可以执行 `apt search openjdk` 命令搜索所有相关软件包。

#### **1.9.3 升级软件包**

更新所有软件包：

```bash
sudo apt upgrade
```

#### **1.9.4 卸载和清理软件包**

**（1）列出已安装的软件包**

```bash
sudo apt upgrade
```

**（2）卸载软件包**

```bash
sudo apt remove <软件包名称> # 卸载软件包
sudo apt purge <软件包名称> # 卸载软件包并清除配置
```

**（3）清理无用依赖**

在我们安装软件包时，`apt` 会自动处理安装它的所有依赖，但是我们在卸载该软件包时，只有本体会被卸载，依赖不会卸载。

清理所有的无用依赖：

```bash
sudo apt autoremove
```


---

### 1.10 **远程操作**

对于 Windows 来说，最常使用方式是本地操作。

而 Linux 系统常常工作在机房的服务器中，显然我们不可能搬个显示器在机房里操作，因此 Linux 的远程操作非常常用。

Linux 中最常用的远程操作方式是 **SSH（Secure Shell）**。通过 SSH，我们可以在自己的电脑上连接到另一台 Linux 主机，在远程主机上执行命令，也可以在两台主机之间传输文件。

Windows 10/11、Linux 和 macOS 都已经可以直接使用 SSH 客户端，因此通常不需要额外安装软件。

同时也非常建议初学者首先从最原始的 SSH 命令开始使用 Linux，在熟悉 Linux 后再选择更加强大的图形化 SSH 客户端。

#### **1.10.1 远程连接：ssh**

**`ssh` 命令：通过 SSH 连接远程主机**

*   **核心参数：**
    *   位置参数：目标主机，格式为 `用户名@主机地址`
    *   `-p`：指定 SSH 端口，若为默认端口 `22` 时可省略

注意，`ssh` 在本地电脑命令行执行，是从本地远程到远程 Linux 计算机。

例如，用户名为 `chriskim`，连接地址为 `192.168.6.122` 的 Linux 计算机，端口默认，则使用以下命令：

```bash
ssh chriskim@192.168.6.122
```

SSH 第一次连接一台陌生的计算机时，会显示该主机的 SSH 密钥指纹，并询问是否信任这台主机。确认连接的地址无误后，输入 `yes` 并回车即可。随后输入远程用户的密码，就可以进入服务器。

**`exit` 命令：退出远程 Shell，返回本地计算机**

另外需要注意的是，只要 SSH 连接断开，在 Shell 里运行的普通任务都会被终止，下文 2.5 节会详细介绍这一点以及提供解决方案。


#### **1.10.2 文件传输：scp**

连接到远程服务器后，我们还经常需要在本地和远程主机之间传输文件。最简单的方式之一是使用 **scp（secure copy）**，注意这个命令也是本地电脑命令行执行哦。

**`scp` 命令：通过 SSH 在本地计算机和远程主机之间传输文件（secure copy）**

* **核心参数：**
  * 位置参数 1：原始对象路径
  * 位置参数 2：目标对象路径
  * `-r`：递归传输目录
  * `-P`：指定 SSH 端口，若为默认端口 `22` 时可省略

**远端路径格式**： `用户名@主机地址:路径`，例如：

```text
chriskim@192.168.6.122:/data/my-project
chriskim@192.168.6.122:~/test.txt
root@192.168.1.100:/data/archive.tar.gz
```

`scp` 通过指定远端路径，完成文件传输（上传和下载），用法几乎和 `cp` 一致，例如：

```bash
scp chriskim@192.168.6.122:~/test.txt .             # 把远程计算机的 test.txt 文件下载到本地
scp -r chriskim@192.168.6.122:/data/my-project D:\  # 把远程计算机的 /data/my-project 目录下载到本地 D 盘
scp D:\archive.zip root@192.168.1.100:/data         # 把本地 D 盘的 archive.zip 上传到远程计算机 /data 目录
scp -r D:\projects root@192.168.1.100:~             # 把本地 D 盘的 projects 目录上传到远程计算机用户家目录
```

---

### 1.11 **目录结构**

Linux 常见目录结构：

```
/
├── bin      常用命令
├── boot     启动相关文件
├── dev      设备文件
├── etc      系统配置
├── home     普通用户的家目录
├── lib      系统库文件
├── media    U盘、光盘等可移动设备挂载点
├── mnt      临时挂载目录
├── opt      第三方软件
├── proc     进程和内核信息
├── root     root 用户的家目录
├── run      系统运行时数据
├── sbin     系统管理命令
├── srv      服务提供的数据
├── sys      硬件和内核信息
├── tmp      临时文件
├── usr      大量程序、库和共享文件
└── var      日志、缓存等经常变化的数据
```

#### **1.11.1 挂载磁盘**

**硬盘**、**U 盘**等设备通常可以在 `/dev` 目录下看到，例如：

```
/dev/sda
/dev/nvme0n1
```

磁盘需要挂载到某个目录后才能访问（后文 2.7 节会介绍），常见的挂载位置有：

```
/mnt
/media
```

#### **1.11.2 安装用户应用**

普通用户自己的**个人文件**一般放在：

```
/home/用户名
```

手动安装的**第三方软件**，则经常会放在：

```
/opt
/usr/local
```

其中 `/opt` 常用于存放相对独立的第三方软件，`/usr/local` 常用于用户或管理员自行安装的软件。

#### **1.11.3 系统安装的软件 /usr**

通过系统包管理器安装的软件，大量文件会位于：

```
/usr
```

其中比较常见的有：

```
/usr/bin      可执行程序
/usr/lib      程序库
/usr/share    文档、图标等共享资源
```

此外还经常看到：

```
/bin
/sbin
```

它们也主要用于存放系统命令。现代很多发行版中，`/bin` 和 `/sbin` 已经分别链接到 `/usr/bin` 和 `/usr/sbin`

#### **1.11.4 修改系统配置 /etc**

Linux 中大量**系统和软件的配置文件**都放在：

```
/etc
```

例如：

```
/etc/ssh
/etc/nginx
/etc/apt
```

#### **1.11.5 查看日志和程序数据 /var**

系统和软件运行过程中产生的数据经常放在：

```
/var
```

其中最常见的是：

```
/var/log      日志
/var/cache    缓存
/var/lib      程序数据
```

排查程序错误时，经常会接触到 `/var/log`

#### **1.11.6 临时存放文件 /tmp**

临时文件通常放在：

```
/tmp
```

`/tmp` 中的内容可能会被系统自动清理，因此不适合长期保存重要文件。

#### **1.11.7 查看系统和硬件信息**

```
/proc    进程和内核运行信息
/sys     设备和内核相关信息
/dev     各种设备文件
```

这些目录中的很多内容并不是普通的硬盘文件，而是由系统动态提供的。

#### **1.11.8 系统启动文件 /boot**

Linux 启动相关的文件一般位于：

```
/boot
```

例如 Linux 内核、初始化文件和引导程序相关文件通常都在这里。

日常使用中一般不需要手动修改 `/boot` 中的内容，随意修改可能导致系统无法引导启动。

---


## 二、常用功能

---

### 2.1 **网络下载**

#### **2.1.1 wget 下载**

`wget` 设计出来偏向于下载文件这个需求，因此参数比较简单：

```bash
# 如果没有安装，请执行
sudo apt install wget -y
# 基本用法：下载到当前目录，并使用原文件名保存
wget https://example.com/file.zip
# -O：指定保存文件名
wget -O myfile.zip https://example.com/file.zip
# -P：下载到指定目录
wget -P /data/downloads https://example.com/file.zip
# -c：断点续传
wget -c https://example.com/file.zip
```

#### **2.1.2 curl 下载**

`curl` 是一个通用的 HTTP 请求客户端，它有极多功能，当然也可以用来下载文件：

```bash
# 如果没有安装，请执行
sudo apt install curl -y
# 下载文件的基本用法：使用服务器上的原文件名保存
curl -O https://example.com/file.zip
# -o：自己指定文件名
curl -o myfile.zip https://example.com/file.zip
# -L：跟随重定向，很多下载链接都需要加
curl -L -O https://example.com/file.zip
# -C：断点续传
curl -L -C - -O https://example.com/file.zip
```

#### **2.1.3 aria2c 下载器**

`aria2c` 是一个专业的下载工具，好比 Windows 上的 IDM 下载器，因此它有非常多下载相关的强化功能，尤其是最常用的并行下载。因此，如果要**下载大文件**建议使用它。

```bash
# 安装
sudo apt install aria2 -y
# 基本用法：下载到当前目录，并使用原文件名保存，另外默认开启断点续传
aria2c https://example.com/file.zip
# -x, -s：并行下载，x 参数代表单服务器最大连接数，s 参数代表把文件切成几段并行下载
aria2c -x 16 -s 16 https://example.com/file.zip
# -o：指定文件名
aria2c -o myfile.zip https://example.com/file.zip
# -d：指定保存目录
aria2c -d /data/downloads https://example.com/file.zip
```

---

### 2.2 **打包和压缩**

#### **2.2.1 tar 打包和压缩**

`tar` 是一个**打包工具**，但它可以帮忙调用 `gzip`，`zstd` 等压缩工具实现**打包  + 压缩**。

同时 `tar` 可以将 Linux 文件系统里的对象元数据储存（例如所有者、所属用户组、对象权限等），因此在 Linux 里 `tar` 是最地道的打包方式。

```bash
# 仅打包
tar -cvf archive.tar dir/
# 解包
tar -xvf archive.tar
# 打包+gzip压缩
tar -cvzf archive.tar.gz dir/
# 解包+gzip解压
tar -xvzf archive.tar.gz
```

参数的含义：

* `c`：创建归档
* `x`：解包归档
* `v`：显示正在处理的文件
* `z`：使用 gzip 压缩/解压
* `f`：后面紧跟归档文件名

另外，还有一些实用的高级用法：

```bash
# 1. 多线程 gzip 压缩
# tar 默认调用的 gz 压缩器仅支持单线程压缩，pigz 压缩器支持多线程，速度更快
# 首先确保安装了 pigz 这个软件包
sudo apt install pigz -y
# 然后压缩/解压时去除 -z 参数，使用 -I 指定压缩器为 pigz
tar -I pigz -cvf archive.tar.gz dir/
tar -I pigz -xvf archive.tar.gz
# 2. zstd 压缩
# zstd 是相比 gzip 更好的压缩算法，它更快，而且通常压缩率更高
# 首先确保安装了 zstd 这个软件包
sudo apt install zstd -y
# 然后压缩/解压时去除 -z 参数，使用 --zstd 指定使用 zstd 算法
tar --zstd -cvf archive.tar.zst dir/
tar --zstd -xvf archive.tar.zst
```

#### **2.2.2 zip 压缩**

zip 可能是当前最流行的压缩格式了，因此也有必要了解怎么使用。

```bash
# 如果没有安装，请执行
sudo apt install zip unzip -y
# 压缩目录
zip -r archive.zip dir/
# 解压
unzip archive.zip
```

#### **2.2.3 7z 压缩**

7z 是一个极为优秀的压缩格式，可以获得非常高的压缩率，不过它的缺点是压缩速度很慢。

```bash
# 如果没有安装，请执行
sudo apt install p7zip-full -y
# 压缩目录
7z a archive.7z dir/
# 解压
7z x archive.7z
```

---

### 2.3 **文本处理补充**

#### **2.3.1 文本统计**

如果你有一个纯文本，需要统计它的长度和行数信息，可以使用 `wc` 命令。

**`wc` 命令：统计文本信息（word count）**

* **核心参数：**
    * 位置参数：想统计文件的路径
    * `-l`：只统计行数
    * `-w`：只统计单词数
    * `-c`：只统计字节数
    * `-m`：只统计字符数

不加任何参数时，`wc` 默认统计行数、单词数、字节数，输出格式如下：

```text
[行数] [单词数] [字节数] [文件名]
```

#### **2.3.2 文本搜索**

如果你希望在文本中搜索某个模式（pattern），`grep` 是一个非常强大的工具。

**`grep` 命令：文本搜索（global regular expression print）**

* **核心参数：**
    * 位置参数 1：搜索内容的正则表达式
    * 位置参数 2：想搜索文件的路径
    * `-i`：忽略大小写
    * `-n`：显示行号
    * `-r`：递归搜索目录
    * `-v`：显示不匹配的行
    * `-w`：只匹配完整单词
    * `-F`：按普通字符串匹配，不解析正则表达式
    * `-C 行数`：显示匹配行前后各n行

`grep` 是一个强大的工具，因此参数非常多，上面我只挑选了最核心的参数，下面是一些示例。

```bash
grep "error" access.log          # 打印匹配（包含error）的行
grep -n "error" access.log       # 打印匹配（包含error）的行和行号
grep -r "error" logs/            # 递归搜索目录中的文件，打印匹配（包含error）的行
grep -v "debug" access.log       # 过滤匹配（包含debug）的行，打印剩下的行
grep -w "err" access.log         # 打印包含单词err的行，不会匹配error中的err
grep -F "192.168.1.100" access.log # 将搜索内容视为普通文本而不是正则表达式（例如这里的.就不是正则表达式的语法了）
grep -C 2 "error" access.log     # 打印匹配（包含error）的行，并打印它的前2行和后2行
```

#### **2.3.3 文本替换**

如果你希望在文本中替换某个字符串，可以使用 `sed` 命令，其查找部分默认按照正则表达式解释。

**`sed` 命令：文本编辑（stream editor）**

* **核心参数：**
    * 位置参数 1：替换方式
    * 位置参数 2：想修改文件的路径
    * `-i`：直接修改源文件，保存后不可恢复！

位置参数 1 指定替换方式，格式为：

```text
s/替换前字符串/替换后字符串/       # 将每一行中的第一个“替换前字符串”替换为“替换后字符串”
s/替换前字符串/替换后字符串/g      # 将每一行中的所有“替换前字符串”替换为“替换后字符串”
s;替换前字符串;替换后字符串;g      # 分隔符可以使用其他符号（如 ! # | @ :），来防止与替换字符串冲突
```

默认情况下，`sed` 不编辑原文件而是将修改后的结果打印出来，如果需要直接落实修改则需要 `-i` 参数：

```bash
sed 's/Before/After/g' test.txt     # 将 test.txt 每一行的所有 Before 替换为 After，输出结果到终端
sed -i 's/Before/After/g' test.txt  # 将 test.txt 每一行的所有 Before 替换为 After，直接修改原文件
```

---

### 2.4 **符号链接和硬链接**

考虑以下场景：编写的代码中大量使用了绝对路径例如 `/mnt/disk_a/project_data`，由于 `disk_a` 已满， `project_data` 目录必须移动到 `/mnt/disk_b/project_data`，但是**代码维护困难，不允许修改代码**。

该场景是不是看起来无解？了解完符号链接后这个问题就能轻松解决了。

#### **2.4.1 符号链接（又称软链接）**

**`ln -s 原对象 链接名` 命令：创建符号链接**

- 符号链接相当于**快捷方式**：删除快捷方式不会影响原始文件，但是反过来删除（或移动）原始文件后，符号链接就会失效。

```bash
# 创建符号链接 link.txt 指向 original.txt
ln -s original.txt link.txt
# 创建符号链接 ~/project 指向 /data/project
ln -s /data/project ~/project
```

开头场景的解决方案：**将原目录视为快捷方式**：

1. 先把数据移走 `mv /mnt/disk_a/project_data /mnt/disk_b`
2. 然后创建符号链接 `ln -s /mnt/disk_b/project_data /mnt/disk_a/project_data`

因为符号链接几乎不占储存空间，同时从程序眼里文件就仿佛真实地存在那里。

#### **2.4.2 硬链接**

硬链接和符号链接不同，它并不是一个“快捷方式”。
创建硬链接后，两个文件名的地位完全相同，它们共同指向同一个 inode（文件数据节点），就仿佛两个 C 语言指针指向同一个对象。

**`ln 原对象 链接名` 命令：创建硬链接**

* 只有**同文件系统的文件**可以创建硬链接
* Linux 会记录一个 inode 被多少个文件名引用，这个数量称为**链接数**
* 硬链接是不会消耗多倍存储空间的，文件只会被储存一遍

```bash
# 创建硬链接 link.txt 指向 original.txt
ln original.txt link.txt
```

**使用场景建议**：

* **硬链接**：需要多个入口访问同一文件、节省空间（如备份中的增量硬链接）、防止误删原文件导致数据丢失。
* **符号链接**：指向不同分区或网络位置、链接目录、需要灵活切换目标（如 /usr/bin/python 指向具体版本）、配置文件管理。


---

### 2.5 **后台任务和终端复用器**

#### **2.5.1 传统后台任务管理**

略

#### **2.5.2 不被挂断的任务**

略

#### **2.5.3 终端复用器**

终端复用器融合了上面两节的功能，同时更加强大和易用。它不仅能实现**多任务便捷地切换**，还**默认不被挂断**。

两个终端复用器工具分别是 `screen` 和 `tmux`，前者是经典老牌工具，后者是现代的更加强大的替代品，**推荐直接学习** `tmux`。

**(1)`screen` 工具**

* **安装**：`sudo apt install screen`
* **创建会话**：`screen` （可以起一个名字 `screen -S train`）
    * 创建会话后默认就会进入该会话
    * 在会话中会有一个和普通 Shell 完全一样的终端，可以任意运行命令：`python train.py`
* **离开当前会话**（相当于最小化，程序依然会运行）：
    * 按快捷键 **<kbd>Ctrl</kbd> + <kbd>A</kbd>**，松开后再按 **<kbd>D</kbd>**
    * 此时会回到原来的 Shell，`screen` 中的程序仍然继续运行
* **重新进入会话**：
    * 首先查看已有会话：`screen -ls`
    * 然后指定会话名重新进入：`screen -r train`

**(2)`tmux` 工具**

`tmux` 工具非常强大，是推荐使用的终端复用器。它有多层级的设计，能像浏览器一样，轻松实现切换标签、分屏等高级操作。

下面只分享最基础的功能，更多内容可以查看文章：[tmux 基础教程](https://www.zouht.com/3846.html)

* **安装**：`sudo apt install tmux`
* **创建会话**：`tmux` （可以起一个名字 `tmux new -s train`）
    * 创建会话后默认就会进入该会话
    * 在会话中会有一个和普通 Shell 完全一样的终端，可以任意运行命令：`python train.py`
* **离开当前会话**（相当于最小化，程序依然会运行）：按快捷键 **<kbd>Ctrl</kbd> + <kbd>B</kbd>**，松开后再按 **<kbd>D</kbd>**
    * 此时会回到原来的 Shell，`tmux` 中的程序仍然继续运行
* **重新进入会话**：
    * 首先查看已有会话：`tmux ls`
    * 然后指定会话名重新进入：`tmux attach -t train` （如果不指定会话名，默认进入上次使用的）

---

### 2.6 **系统资源查询**

Windows 有任务管理器来查看系统资源的使用情况，相同的，Linux 也有丰富的工具来查询和管理系统资源，本节将会介绍以下工具：

* 任务管理器（CPU、内存和进程）：`top`, `htop`
* 进程中止：`kill`, `pkill`
* 磁盘状态查看：`du`, `df`, `lsblk`, `iotop`
* 网络状态查看：`ifconfig`, `iftop`, `nload`

#### **2.6.1 任务管理器**

本节将会介绍查看管理 CPU、内存和进程的任务管理器 top 和 htop，前者是绝大多数 Linux 发行版都会自带的系统组件，后者需要手动安装，但是更为强大和好用。

**(1) `top` 工具 (table of processes)**

使用 `top` 命令即可打开任务管理器，打开后用 **<kbd>q</kbd>** 或 **<kbd>Ctrl</kbd> + <kbd>C</kbd>** 退出。

`top` 会占满终端并自动刷新，界面如下：

```
lzh@lzh123456:~$ top
top - 21:18:53 up 0 min,  1 user,  load average: 0.07, 0.02, 0.00
Tasks:  28 total,   1 running,  27 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  7979996 total,  6927000 free,   443720 used,   609276 buff/cache
KiB Swap:  2097152 total,  2097152 free,        0 used.  7380356 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
      1 root      20   0   77636   8800   6700 S   0.0  0.1   0:00.18 systemd
      2 root      20   0    3820   2520   2392 S   0.0  0.0   0:00.00 init-systemd(Ub
      3 root      20   0    3680   2220   2120 S   0.0  0.0   0:00.00 init-watcher
      9 root      20   0    3988   2456   2316 S   0.0  0.0   0:00.00 init
     66 root      19  -1   86472  13248  12676 S   0.0  0.2   0:00.05 systemd-journal
     76 root      20   0   43260   4108   3200 S   0.0  0.1   0:00.05 systemd-udevd
     97 systemd+  20   0   71740   5816   5216 S   0.0  0.1   0:00.01 systemd-network
    267 systemd+  20   0   70508   5976   5444 S   0.0  0.1   0:00.02 systemd-resolve
    270 root      20   0  289548   8572   6076 S   0.0  0.1   0:00.06 accounts-daemon
    271 root      20   0   70456   5840   5212 S   0.0  0.1   0:00.02 systemd-logind
    272 daemon    20   0   28348   2624   2412 S   0.0  0.0   0:00.00 atd
    273 message+  20   0   50120   4424   3768 S   0.0  0.1   0:00.01 dbus-daemon
    277 root      20   0   31764   3260   2960 S   0.0  0.0   0:00.00 cron
    279 root      20   0  171268  17604   9460 S   0.0  0.2   0:00.06 networkd-dispat
    280 syslog    20   0  263060   4596   3516 S   0.0  0.1   0:00.01 rsyslogd
    289 root      20   0  187704  20568  12556 S   0.0  0.3   0:00.05 unattended-upgr
    298 root      20   0  288896   6732   5856 S   0.0  0.1   0:00.00 polkitd
    299 root      20   0   14908   2312   2160 S   0.0  0.0   0:00.00 agetty
    300 root      20   0   72316   6180   5436 S   0.0  0.1   0:00.00 sshd
    351 root      20   0   61708   5120   4664 S   0.0  0.1   0:00.00 systemd-timedat
    367 root      20   0    3828   1492   1364 S   0.0  0.0   0:00.00 SessionLeader
    368 root      20   0    3896   1356   1160 S   0.0  0.0   0:00.00 Relay(369)
    369 lzh       20   0   23016   5048   3472 S   0.0  0.1   0:00.03 bash
```

**顶部的五行信息**的格式：

```
top - 21:18:53 up 0 min,  1 user,  load average: 0.07, 0.02, 0.00
当前时间；系统已运行时间；当前登录用户数；过去 1、5、15 分钟的平均负载

Tasks:  28 total,   1 running,  27 sleeping,   0 stopped,   0 zombie
进程总数；正在运行的进程数；休眠进程数；已停止进程数；僵尸进程数

%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
用户进程占用；内核占用；调整过 nice 的进程占用；CPU 空闲；等待 I/O；硬件中断；软件中断；被虚拟机宿主机占用

KiB Mem :  7979996 total,  6927000 free,   443720 used,   609276 buff/cache
物理内存总量；空闲内存；已使用内存；缓冲区和缓存

KiB Swap:  2097152 total,  2097152 free,        0 used.  7380356 avail Mem
Swap 总量；Swap 空闲；Swap 已使用；预计可用物理内存
```

除了显示当前系统的状态外，`top` 还能显示和管理进程，这就是下面表格显示的内容。

表头每一列的含义：

* PID – 进程编号
* USER – 启动该进程的用户
* PR – 进程调度优先级，数值越小优先级越高
* NI – 进程 nice 值，数值越小优先级越高
* VIRT – 虚拟内存总量
* RES – 实际驻留在物理内存中的大小
* SHR – 共享内存大小
* S – 进程状态：R 运行，S 可中断睡眠，D 不可中断睡眠，T 已暂停，Z 僵尸进程，I 空闲内核线程
* %CPU – CPU 使用率
* %MEM – 物理内存使用率
* TIME+ – 进程累计占用 CPU 的时间
* COMMAND – 进程对应的命令或程序名

然后我们就可以用 <kbd>↑</kbd> <kbd>↓</kbd> 和 <kbd>PGUP</kbd> <kbd>PGDN</kbd>，来滚动和翻页整个表格了，除此之外，还可以输出大写 <kbd>P</kbd> 以 CPU 占用排序，输入大写 <kbd>M</kbd> 以内存占用排序。

**(2) `htop` 工具**

`htop` 相当于加强版的 `top`，界面更美观易用，同时功能也更强大。

首先安装：`sudo apt install htop -y`

使用 `htop` 命令即可打开任务管理器，打开后用 **<kbd>q</kbd>** 或 **<kbd>Ctrl</kbd> + <kbd>C</kbd>** 退出。

`htop` 会占满终端并自动刷新，界面如下：

![htop.png](images%2Fhtop.png)

`htop` 不仅可以纯键盘操作，还可以用鼠标操作。例如可以用滚轮来滚动进程列表，点击表头可以切换排序列以及排序方向，点击下方的按钮可以选择功能。因此 `htop` 的使用难度就很低了。

两个常用的功能：

* 搜索：按 F3 或者鼠标点击 Search 按钮，接着就可以用关键字搜索进程了。
* 中止：高亮选中一行进程后按 F9 或者鼠标点击 Kill 按钮，会进入信号发送界面，选择 15 SIGTERM 发送来请求中止进程，或者发送 9 SIGKILL 来强制中止进程。

#### **2.6.2 进程中止**

上一节介绍的 `htop` 已经有中止进程的功能了，不过 Linux 自身也有专门的命令。

**(1) `kill` 命令：杀死指定 ID 进程**

使用 `kill 进程ID` 来杀死进程，进程 ID 可以通过 `top` 或者 `htop` 查到。

`kill` 默认发送 SIGTERM 即请求中止进程，如果进程已经完全卡死不响应，可以发送 SIGKILL 来强制中止进程，使用 `kill -9 进程ID`

**(2) `pkill` 命令：杀死指定正则表达式的进程**

使用 `pkill 正则表达式` 来杀死进程，所有进程名匹配上正则表达式的进程都会被一起杀死，因此可能一次杀多个。

`pkill` 默认匹配进程名，如果想匹配完整的启动命令，可以使用 `-f` 参数，例如：`pkill -f "python.*train.py"`

同样，`pkill` 默认发送 SIGTERM 即请求中止进程，如果进程已经完全卡死不响应，可以发送 SIGKILL 来强制中止进程，使用 `pkill -9 正则表达式`

#### **2.6.3 磁盘状态查看：du、df、lsblk、iotop**

**(1) `du` 命令：查询对象磁盘占用（disk usage）**

* **核心参数：**
    * 位置参数：对象路径
    * `-s` ：只显示汇总结果，不每行列出所有对象的大小
    * `-h` ：让容量自动使用 KB、MB、GB 等易读单位

`du -sh` 的调用方式基本上是最常用的固定搭配：

```bash
du -sh /var/log   # 查看一个目录的总大小
du -sh /var/log/* # 查看一个目录下所有对象的大小
```

**(2) `df` 命令：查询文件系统空间（disk free）**

`df` 用于查看**已经挂载**的文件系统还有多少可用空间。因此，一块尚未挂载的磁盘或分区不会出现在 `df` 中。

`-h` 参数让容量自动使用 KB、MB、GB 等易读单位，

```bash
df -h
```

输出示例：

```
lzh@lzh123456:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
none            3.9G     0  3.9G   0% /lib/modules/6.18.58.1-microsoft-standard-WSL2
/dev/sdb         97M   97M     0 100% /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2
none            3.9G  4.0K  3.9G   1% /mnt/wsl
drivers         251G  234G   17G  94% /usr/lib/wsl/drivers
/dev/sdd       1007G  2.3G  954G   1% /
none            3.9G   36K  3.9G   1% /mnt/wslg
none            3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs          3.9G  3.4M  3.8G   1% /init
none            3.9G     0  3.9G   0% /dev
none            3.9G  560K  3.9G   1% /run
none            3.9G     0  3.9G   0% /run/lock
none            3.9G     0  3.9G   0% /run/shm
none            3.9G   68K  3.9G   1% /mnt/wslg/versions.txt
none            3.9G   68K  3.9G   1% /mnt/wslg/doc
C:\             251G  234G   17G  94% /mnt/c
D:\             452G  392G   61G  87% /mnt/d
E:\             250G  222G   29G  89% /mnt/e
tmpfs           780M  4.0K  780M   1% /run/user/1000
```

每一列分别是：

* Filesystem – 文件系统位置
* Size – 总容量
* Used – 已使用空间
* Avail – 可用空间
* Use% – 使用率
* Mounted on – 挂载位置

**(3) `lsblk` 命令：查询磁盘和分区（list block devices）**

`lsblk` 用于查看计算机中的磁盘、分区以及它们的挂载关系。因此，即使是空盘，它也会出现在 `lsblk` 里。

```bash
lsblk
```

输出示例：

```
lzh@lzh123456:~$ lsblk
NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda    8:0    0 722.9M  1 disk
sdb    8:16   0  97.4M  1 disk /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2
sdc    8:32   0     2G  0 disk [SWAP]
sdd    8:48   0     1T  0 disk /mnt/wslg/distro
```

其中重要的列有：

* `NAME` – 设备名称
* `SIZE` – 容量
* `TYPE` – 类型，例如 `disk` 为整块磁盘，`part` 为分区
* `MOUNTPOINTS` – 挂载位置

**(4) `iotop` 工具：查询磁盘 I/O**

有时候磁盘空间并没有满，但系统仍然非常卡，这可能是某个程序正在大量读写磁盘。此时可以使用 `iotop` 查看各进程的磁盘读写情况。

首先安装：

```bash
sudo apt install iotop -y
```

然后运行：

```bash
sudo iotop
```

它的使用方式和 `top` 类似，会实时显示各进程的磁盘读写速度。其中主要关注：

* `DISK READ` – 磁盘读取速度
* `DISK WRITE` – 磁盘写入速度
* `COMMAND` – 对应的程序

按方向键可以导航，按 **<kbd>q</kbd>** 可以退出。

#### **2.6.4 网络状态查看**

**（1）`ifconfig` 命令：查询网络接口**

`ifconfig` 可以查看计算机的网络接口、IP 地址以及网络流量等信息。

首先安装：

```bash
sudo apt install net-tools
```

然后运行：

```bash
ifconfig
```

输出示例：

```
lzh@lzh123456:~$ ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.31.150.248  netmask 255.255.240.0  broadcast 172.31.159.255
        inet6 fe80::215:5dff:fefc:fd5b  prefixlen 64  scopeid 0x20<link>
        ether 00:15:5d:fc:fd:5b  txqueuelen 1000  (Ethernet)
        RX packets 24  bytes 10527 (10.5 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 51  bytes 5120 (5.1 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 14  bytes 2855 (2.8 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 14  bytes 2855 (2.8 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

这里最常关注的是：

* `eth0` – 网络接口名称（一般物理网口以 `eth`，`ens`，`eno`，`enp` 开头）
* `inet` – IPv4 地址和子网掩码
* `inet6` – IPv6 地址和前缀长度
* `RX` – 接收的数据包累计数量和累计大小
* `TX` – 发送的数据包累计数量和累计大小

`ifconfig` 是比较经典的工具，现在较新的 Linux 系统主要使用 `ip addr` 命令代替它，效果和 `ifconfig` 类似。

**（2）`iftop` 工具：查询网络连接流量**

如果想知道“到底是哪个远程地址正在占用网络”，可以使用 `iftop`。

首先安装：

```bash
sudo apt install iftop -y
```

然后运行：

```bash
sudo iftop
```

`iftop` 会实时显示本机与其他地址之间的网络连接以及对应流量，因此比较适合排查：

* 哪个服务器正在大量传输数据
* 当前主要连接到了哪些地址
* 哪条网络连接占用了最多带宽

如果计算机有多个网卡，可以指定网络接口：

```bash
sudo iftop -i eth0
```

**（3）`nload` 工具：查询网卡总流量**

如果并不关心具体是哪个连接，只想看看当前总下载和上传速度，那么 `nload` 会更加直观。

首先安装：

```bash
sudo apt install nload -y
```

然后运行：

```bash
nload
```

界面中会分别显示：

```
Incoming
当前下载速度
Outgoing
当前上传速度
```

如果计算机存在多个网络接口，可以使用 **<kbd>←</kbd>** 和 **<kbd>→</kbd>** 切换。按 **<kbd>q</kbd>** 退出。

---

### 2.7 **磁盘挂载**

#### **2.7.1 挂载的含义**

**挂载（mount）** 是指将存储设备（磁盘分区、U盘、光盘、网络存储等）关联到 Linux 文件系统目录树中某个目录（称为**挂载点**）的过程，使该设备上的文件可以被访问。

Linux 与 Windows 不同：Windows 用盘符（C:、D:）区分磁盘；Linux 只有一棵统一的目录树，所有存储设备都必须"挂载"到某个目录下才能使用。

#### **2.7.2 挂载磁盘：lsblk、mount**

* 对于带桌面环境的 Linux，例如 Ubuntu Desktop，插入 U 盘或移动硬盘后通常会自动挂载，因此一般不需要手动操作。
* 但在服务器 Linux 中，系统通常只会识别设备，而不会自动挂载。

插入设备后，先使用 `lsblk` 查看挂载情况，输出示例：

```
NAME   SIZE TYPE MOUNTPOINTS
sda    500G disk
└─sda1 500G part /
sdb     64G disk
└─sdb1  64G part
```

第四列 `MOUNTPOINTS` 表示挂载点。这里 `/dev/sda1` 已经挂载到根目录 `/`，而新插入的 `/dev/sdb1` 的 `MOUNTPOINTS` 为空，说明它还没有挂载。

注意，通常需要挂载的是**磁盘中的分区**，例如 `/dev/sdb1`，而不是整块磁盘 `/dev/sdb`。

首先创建一个目录作为挂载位置：

```bash
sudo mkdir -p /mnt/usb
```

然后使用 `mount` 把 `/dev/sdb1` 挂载到 `/mnt/usb`：

```bash
sudo mount /dev/sdb1 /mnt/usb
```

此时正常来说就完成了挂载，`ls /mnt/usb` 看到的就是 `/dev/sdb1` 文件系统里面的内容，向 `/mnt/usb` 写入文件也会实际写入这块磁盘。

再次使用 `lsblk` 确认挂载结果：

```text
NAME   SIZE TYPE MOUNTPOINTS
sda    500G disk
└─sda1 500G part /
sdb     64G disk
└─sdb1  64G part /mnt/usb
```

除了 `/mnt/usb` 外，挂载位置本身没有特殊要求，只要是一个存在的目录即可。例如：

```bash
sudo mkdir -p /data/backup
sudo mount /dev/sdb1 /data/backup
```

需要注意，如果把文件系统挂载到一个原本已经存在文件的目录上，那么这个目录原来的文件并不会被删除，但在挂载期间会暂时看不到。因此建议使用专门创建的**空目录作为挂载点**。

#### **2.7.3 卸载磁盘：umount**

移动设备在拔出之前，最好先进行卸载，否则还有尚未真正写入磁盘的数据时，直接拔出可能导致数据丢失或文件系统损坏。

使用 `umount` 命令卸载（注意命令叫做 `umount`，而不是 `unmount`）：

```bash
sudo umount /mnt/usb  # 可以指定挂载点
sudo umount /dev/sdb1 # 也可以指定设备
```

卸载完成后再次运行：

```bash
lsblk
```

可以看到 `/dev/sdb1` 仍然存在，但是 `MOUNTPOINTS` 已经为空：

```
NAME   SIZE TYPE MOUNTPOINTS
sdb     64G disk
└─sdb1  64G part
```

这时就可以安全拔出设备了。

如果卸载时提示 `target is busy`，说明还有程序正在使用这个挂载目录。例如当前 Shell 正好位于 `/mnt/usb` 中，也会导致无法卸载。

---

### 2.8 **环境变量**

在 Linux 的安装教程、软件配置和开发环境中，经常可以看到下面这样的命令：

```bash
export PATH="/opt/myapp/bin:$PATH"
export LD_LIBRARY_PATH="/opt/myapp/lib:$LD_LIBRARY_PATH"
export CUDA_VISIBLE_DEVICES=0,1,2,3
```

这些命令都与环境变量有关。本节将简单介绍环境变量是什么，并重点介绍两个非常常见的特殊环境变量：`PATH` 和 `LD_LIBRARY_PATH`。

#### **2.8.1 变量和环境变量**



#### **2.8.2 特殊环境变量：PATH**

`PATH` 是 Linux 中最重要的环境变量之一，它告诉 shell：**当你输入一个命令时，应该去哪些目录里查找对应的可执行文件**。

使用 `echo $PATH` 查看当前的 `PATH`，将会显示一个使用 `:` 分隔的目录列表，例如：

```bash
echo $PATH
# 输出示例：
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

假如执行命令 `ls`，我们并没有告诉 Shell `ls` 程序具体位于哪里。此时 Shell 就会按照 `PATH` 中的顺序，从**左到右依次搜索**这些目录，寻找名为 `ls` 的可执行程序。

可以使用 `which` 查看某个命令实际对应的位置：

```bash
which ls
# /usr/bin/ls        ← 说明 ls 是在 /usr/bin 里找到的，因为该目录在 PATH 中

which python3
# /usr/bin/python3
```

**新增一个 `PATH` 目录**：

```bash
export PATH="/opt/myapp/bin:$PATH" 
# 注意不要覆盖 `PATH`，而是用冒号 `:` 拼接：
```


#### **2.8.3 特殊环境变量：LD_LIBRARY_PATH**

`LD_LIBRARY_PATH` 是 Linux 动态链接器（`ld.so`）使用的环境变量，它告诉系统：**程序在运行时，应该去哪些额外的目录里查找共享库（`.so` 文件）**。

`LD_LIBRARY_PATH` 与 `PATH` 的区别：

| 变量 | 作用对象 | 查找什么 |
| :--- | :--- | :--- |
| `PATH` | 你输入命令时 | 查找**可执行文件** |
| `LD_LIBRARY_PATH` | 程序运行时 | 查找**动态链接库 (.so)** |

**查看当前 `LD_LIBRARY_PATH` 设置**：

```bash
echo $LD_LIBRARY_PATH
```

**`export` 命令：新增一个 `LD_LIBRARY_PATH` 目录**：

```bash
# 假如某个程序需要的动态链接库位于：`/opt/myapp/lib`
export LD_LIBRARY_PATH="/opt/myapp/lib:$LD_LIBRARY_PATH"
# 注意不要覆盖 `LD_LIBRARY_PATH`，而是用冒号 `:` 拼接：
```

**`ldd` 命令：查看可执行文件依赖的动态链接库**：

```bash
ldd /usr/bin/ls
```

---

### 2.9 **Bash 配置文件 .bashrc**

---

### 2.10 **拾遗补缺**


---

## 三、常见需求与工具

---

### 3.1 **系统服务管理**

如果希望一个程序长期在后台运行、开机自动启动，或者程序崩溃后自动重新启动，通常需要将它配置成一个**系统服务**。

现代 Ubuntu 等 Linux 发行版主要使用 `systemd` 管理系统服务，最常用的工具是：

* `systemctl`：启动、停止、重启和查看服务
* `systemd service`：定义一个系统服务
* `systemctl enable`：设置开机自动启动

需要注意，很多旧教程会使用 `service`、`init.d` 等方式管理服务，现在仍可能看到，但现代 Linux 通常以 `systemd` 为主。

---

### 3.2 **系统日志和故障排查**

如果某个服务启动失败、系统突然重启、硬件出现异常，第一件事通常应该是**查看日志**。

常见工具和位置包括：

* `journalctl`：查看 systemd 收集的系统和服务日志
* `dmesg`：查看 Linux 内核产生的信息，硬件和驱动故障排查中非常常用
* `/var/log`：传统日志文件所在目录

---

### 3.3 **定时和自动执行任务**

如果希望 Linux 在指定时间自动执行某个命令，例如：

* 每天凌晨自动备份
* 每小时执行一次脚本
* 每周自动清理文件

可以了解：

* `cron` / `crontab`：经典的 Linux 定时任务工具
* `systemd timer`：systemd 提供的定时任务机制
* `at`：在未来某个时间只执行一次任务

简单的周期任务使用 `cron` 非常常见，而已经使用 systemd 管理的服务通常也可以搭配 `systemd timer`。

---

### 3.4 **Shell 脚本和自动化**

如果发现自己经常需要连续执行相同的一组 Linux 命令，就可以考虑把这些命令写成 **Shell 脚本**。

Shell 脚本可以进一步实现：

* 顺序执行多个命令
* 条件判断
* 循环
* 函数
* 接收命令行参数
* 根据上一条命令是否成功决定下一步操作

Shell 脚本非常适合简单的系统管理和自动化任务，但如果逻辑逐渐变得复杂，使用 Python 等更加完整的编程语言通常会更容易维护。

---

### 3.5 **网络配置和排障**

网络问题种类很多，不同问题通常需要不同工具：

* `ifconfig` / `ip addr`：查看网络接口和 IP 地址
* `ip route`：查看和管理路由
* `ping`：测试目标是否能够连通
* `ss`：查看网络连接和监听端口
* `dig` / `nslookup`：查询 DNS
* `traceroute` / `tracepath`：查看数据包经过的网络路径
* `tcpdump`：抓取和分析网络数据包
* `nmap`：探测网络中的主机和开放端口

---

### 3.6 **防火墙**

---

### 3.7 **SSH 安全性**

前文已经介绍了使用用户名和密码通过 SSH 登录服务器。实际长期使用服务器时，更推荐进一步了解 **SSH 密钥认证**。

相关工具和配置包括：

* `ssh-keygen`：生成 SSH 密钥
* `~/.ssh/authorized_keys`：服务器允许登录的公钥
* `~/.ssh/config`：客户端 SSH 配置
* `/etc/ssh/sshd_config`：SSH 服务端配置
* `PasswordAuthentication`：控制密码认证
* `PermitRootLogin`：控制 root 远程登录

使用 SSH 密钥后，不仅可以避免反复输入密码，在正确配置的情况下安全性也通常更高。

修改 SSH 服务端配置时，需要确保新的登录方式已经测试成功，再关闭原有登录方式，否则可能导致自己无法再次连接服务器。

---

### 3.8 **高级文件同步**

---

### 3.9 **磁盘、分区和文件系统**

---

### 3.10 **用户和权限的高级功能**

---

### 3.11 **硬件和驱动**

如果需要查看 Linux 识别到了哪些硬件，或者排查设备和驱动问题，可以了解：

* `lspci`：查看 PCI / PCIe 设备
* `lsusb`：查看 USB 设备
* `lscpu`：查看 CPU 信息
* `dmidecode`：查看 BIOS、内存、主板等 DMI 信息
* `lsmod`：查看当前已经加载的内核模块
* `modprobe`：加载或卸载内核模块
* `dmesg`：查看内核和驱动产生的信息

---