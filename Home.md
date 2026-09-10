# command not found：PATH 问题排查

记录于 2026-09。环境：甲骨文云 ARM 实例（Ubuntu），通过 VS Code Remote-SSH 连接。

安装器报告成功，但命令找不到。这个模式会反复出现——Claude Code、Jekyll 的 `bundle`、任何装到用户目录的工具都可能触发。

---

## 症状

安装器输出一切正常：
 
```
✔ Claude Code successfully installed!
  Version: 2.1.266
  Location: ~/.local/bin/claude
```

但紧接着：

```
$ claude
claude: command not found

$ source ~/.bashrc
$ claude --version
（无任何输出）
```

二进制文件确实存在，`ls -l ~/.local/bin/claude` 能看到，但 shell 找不到它。

---

## 两个独立的原因

这是两个不同的问题，容易混在一起，**要分开处理**。

### 原因一：安装器没有自动改 .bashrc

它只是把命令**打印出来**让你自己执行：

```
⚠ Setup notes:
  ● Native installation exists but ~/.local/bin is not in your PATH. Run:
    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

看到 "Installation complete" 就以为全部搞定了，实际上这一步还等着你手动做。

### 原因二：Ubuntu 的 .bashrc 对非交互式 shell 提前 return

即使把 PATH 加到了 `.bashrc`，VS Code 的集成终端仍然可能找不到命令。

Ubuntu 默认的 `~/.bashrc` 开头有这样一段：

```bash
case $- in
    *i*) ;;
      *) return;;
esac
```

非交互式 shell 走到这里直接 `return`，**后面的内容全部跳过**。而 `>>` 是追加到文件末尾的，正好落在被跳过的区域里。

VS Code 远端启动的 shell 不一定是交互式登录 shell，所以普通 SSH 会话正常、VS Code 终端却报错。

---

## 判断自己属于哪一种

```bash
# 1. 文件到底在不在
ls -l ~/.local/bin/claude

# 2. 临时加上 PATH 看能不能跑
export PATH="$HOME/.local/bin:$PATH"
claude --version

# 3. .bashrc 里有没有那行，在第几行
grep -n '.local/bin' ~/.bashrc
```

| 现象 | 结论 |
|---|---|
| 步骤 1 报 No such file | 安装本身失败，重装 |
| 步骤 2 能出版本号 | 纯 PATH 问题 |
| 步骤 3 无输出 | 原因一：没写进配置 |
| 步骤 3 有输出但行号很大 | 原因二：位置不对 |
| SSH 里正常、VS Code 终端报错 | 原因二 |

---

## 解决

一次性把两个问题都处理掉——删掉末尾那行，插到文件第一行：

```bash
sed -i '/export PATH="$HOME\/.local\/bin:$PATH"/d' ~/.bashrc
sed -i '1i export PATH="$HOME/.local/bin:$PATH"' ~/.bashrc
source ~/.bashrc
head -3 ~/.bashrc
```

验证：

```bash
claude --version
claude doctor
```

VS Code 里还要让远端服务重新读环境变量：

`Ctrl+Shift+P` → `Developer: Reload Window`

### 备选：写进 .profile

`~/.profile` 由登录 shell 读取，不受那段 `case` 影响：

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile
```

需要重新登录才生效。

---

## 同一个坑的其他位置

PATH 的问题不是某个工具特有的。这台机器上目前有三处：

| 目录 | 属于 |
|---|---|
| `~/.local/bin` | Claude Code 原生安装 |
| `~/.gems/bin` | Ruby gem（bundler、jekyll） |
| `~/.npm-global/bin` | npm 全局包（如果用了 npm 安装路径） |

三者的处理方式完全一样：**export 语句放在 `.bashrc` 最顶部**。

如果哪天 `bundle` 或 `jekyll` 报 command not found，先来看这一页，不用重新排查。

---

## 教训

- 安装器说 "complete" 不等于可用，**看它有没有附带 Setup notes**
- `>> ~/.bashrc` 这个写法在 Ubuntu 上有陷阱，位置比内容更重要
- 普通 SSH 会话和 VS Code 集成终端的行为可能不一致，排障时要分别测
- 用 `curl ... | bash` 时下载中断会静默失败，改成先下载再执行：

```bash
curl -fsSL <url> -o /tmp/install.sh
bash /tmp/install.sh
```
