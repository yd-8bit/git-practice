# Git 学习笔记

> 整理自一次边做边问的 Git 实操对话。主线：概念 → 建仓库 → 提交 → 看历史 → 分支 → 撤销 → 连 GitHub → 冲突。

## 0. 学习目标与方式

- 目标：从零学会用 Git，并把它连上 GitHub。
- 方式：**每一步自己敲命令、自己看结果**，有疑问随时问；不是看别人操作。
- 关键体会：命令不靠背，边用边查；先会常用的一小撮，再慢慢加。

## 1. 先搞懂概念

**Git 是什么**：一个装在电脑上的版本管理工具，相当于文件的"时间机器 + 存档点"。它记录每次修改，能回到任意版本、对比差异、多人合并。

**Git 和 GitHub 的区别**：Git 是本地工具，存版本历史；GitHub 是云端网站，用来存放和分享 Git 项目。

**终端与命令语言**：
- cmd 是 Windows 老命令行（批处理语法）；PowerShell 是新一些的（基于 .NET）。
- `cd`、`mkdir`、`git` 这类命令两个窗口都能用；PowerShell 多了 `Get-ChildItem` 等内置命令、对象管道、`$变量`、`Invoke-RestMethod` 等。
- 命令行是 shell 语言，不是必须先啃完的课；够用就行。
- 最小命令集：`cd`、`ls`/`dir`、`mkdir`、`git`、`Ctrl+C`。

**文件与打开方式**：
- `notepad 文件`：用记事本打开文件。
- `start 文件`：让系统按扩展名找默认关联程序打开。
- 文件本质是一串字节，不同类型用不同程序：图片→看图/画图，Excel→Excel/WPS，PDF→浏览器，压缩包→解压软件，纯文本→记事本。
- `start` 是非阻塞的：不等程序关掉就返回命令行；`notepad` 通常会等（某些情况可能脱离控制台，未必卡住）。
- 记事本可打开任意纯文本文件，后缀没有硬性要求；二进制文件用它会乱码。

**【我的提问】**
- Git 是什么？我有它但不知道它是干嘛的。
- cmd 和 PowerShell 有什么区别？具体哪些功能 cmd 不能用？
- 命令框里的命令是什么语言，我怎么没学过？不会这些命令，需要专门学一手吗？
- cmd 能做到的 PowerShell 是不是都能做到？→ 基本能，只是写法不同。
- `notepad` 是什么意思？和文件后缀有关吗？图片/Excel 用什么打开？`start` 是自动找程序吗？非阻塞是什么？

> 🔜 **进阶（以后学）**：PowerShell 脚本与 profile 配置、管道与对象处理、批处理 `.bat`

## 2. 从零建仓库

- 打开终端：`Win + R` → 输入 `cmd` → 再输入 `powershell`（或直接开 `pwsh`）。
- 进入目录：`cd 路径`；相对路径 `.\Desktop\文档处理区` 和绝对路径都可以。
- 新建文件夹：`mkdir git练习`。
- 初始化仓库：`git init`。成功后当前文件夹里生成隐藏的 `.git`。
- `.git` 是仓库本体，**可以看，但别删、别手动改**。
- 看隐藏的 `.git`：资源管理器 →「查看」→ 勾选「隐藏的项目」；或 PowerShell 里 `ls -Force`；cmd 里 `dir /a`。
- 作用范围：当前文件夹及其所有子文件夹。**别在大而杂的目录（桌面、用户目录、C盘根目录）里 init**，否则会把无关/系统/敏感文件全卷进来，又慢又乱。
- 能管什么：代码和文本最理想（可逐行对比）；文档、表格、图片也能管，但它们是二进制，只能整份换版本，看不出一句话/一个格子的变化，仓库也会变大。日常文档用网盘更划算。
- 配置身份（提交必需）：
  - `git config --global user.name "你的名字"`
  - `git config --global user.email "你的邮箱"`

**config 是什么**：configuration，配置。`git config` 是读写 Git 配置项；`--global` 表示对这台电脑所有仓库生效；`user.name` / `user.email` 是配置项名字。

**找 GitHub 邮箱**：登录 github.com → 右上头像 → Settings → Emails。`@gmail.com` 是 Google 的 Gmail 邮箱；配置 Git 不需要登录邮箱，只要地址，真要登录去 mail.google.com。

**【我的提问】**
- 你不应该从创建就开始教我吗？不然我还是不会。→ 改成"自己敲、我当教练"。
- `git init` 是初始化吗？只在当前文件夹生效吗？在更大的文件夹里用会怎样？
- Git 只管代码吗，文档、表格行不行？
- 图形界面能看到 `.git` 吗？看不到怎么办？
- 你们 AI 是不是就是这样创建文件的？→ 本质就是执行命令/写文件。
- config 是什么意思？之前建过 GitHub 邮箱能先帮我找找吗？（本机没找到，去 GitHub 设置里看）

> 🔜 **进阶（以后学）**：`.gitignore` 规则进阶、子模块、换行符配置、仓库迁移

## 3. 核心工作流：status → add → commit

**三个区域**：工作区（正在编辑的文件）→ 暂存区（准备提交）→ 版本库（永久存档）。

**日常循环**：改文件 → `git status` → `git add 文件` → `git commit -m "说明"`。

- `git status` 读法：
  - `On branch master`：当前在 master 分支
  - `No commits yet`：还没有任何提交
  - `Untracked files`：新文件，Git 还没跟踪 → 用 `git add`
  - `Changes not staged for commit`：改了但没放进暂存区 → 先 `git add`
  - `Changes to be committed` / `new file:`：暂存区里，准备提交
  - `nothing to commit`：没有可提交的改动
- `git add`：把文件加入暂存区 / 开始跟踪。
- `git commit -m "说明"`：正式存档，生成一条提交和哈希。
- `git diff`：比较工作区与最近提交，`-` 是被删的旧行，`+` 是新加的行。
- 中文乱码原因：Windows PowerShell 5.1 默认 GBK。写法：`Set-Content 笔记.txt "内容" -Encoding UTF8`。
- 永久 UTF-8：
  - 办法一：`notepad $PROFILE`，加一行 `$PSDefaultParameterValues['*:Encoding'] = 'utf8'`，重开窗口。
  - 办法二：装 PowerShell 7，`winget install --id Microsoft.PowerShell --source winget -e`；以后输入 `pwsh`，默认 UTF-8。老窗口可以关掉。
- 中文文件名显示转义：`git config --global core.quotepath false`。

**【我的提问】**
- 上两个操作（status / diff）没看懂。→ 逐行解释见上。
- 每次记录都要 commit 吗？→ 不用。一个完整小功能做完、修好一个 bug、能说清的一段改动做完时 commit，写清说明；别攒太久，也别改一个字就一次。
- 不能永久设置成 UTF-8 吗？→ 能，见上。
- 怎么用 PowerShell 指令装新版本？原来的窗口还要吗？→ 装完关掉旧的。

> 🔜 **进阶（以后学）**：`git add -p` 分块暂存、`git commit --amend`、图形化 diff、提交规范

## 4. 看历史与找回过去

- `git log`：完整哈希、`(HEAD -> master)`、作者、日期、说明。
- `git log --oneline`：一行一条，短哈希 + 位置 + 说明。
- `HEAD`：当前位置指针；`HEAD~1`：上一个版本。
- `git show HEAD~1:笔记.txt`：显示上一次存档时的文件内容（时间机器）。
- `git diff HEAD~1 HEAD`：对比上一版和当前版。
- 7 位（一般 7~8 位）十六进制 = 提交的**短哈希**；完整是 40 位 SHA-1，由提交内容算出的摘要，内容一变哈希就变；用于唯一定位某个提交，**不用背，现查现抄**。

**【我的提问】**
- 编号怎么记得住啊？→ 不靠记：`git log --oneline` 现查现抄，或用 `HEAD`、`HEAD~1`、分支名/标签。
- 7 位十六进制是什么？→ 短哈希 / 提交身份号。

> 🔜 **进阶（以后学）**：`git blame`、`git bisect`、日志过滤、命令别名

## 5. 分支

**一句话**：分支是一条并行时间线。想试新东西又怕弄坏 master，就开个分支做；成了合回来，砸了删掉。

- 新建并切换：`git switch -c 实验`（`switch` 切换，`-c` 新建）。
- 查看分支：`git branch`，带 `*` 的是当前分支。
- 在分支上改文件、`add`、`commit`，master 不受影响。
- 切回：`git switch master`。
- 合并：`git merge 实验`（快进合并会显示 `Fast-forward`）。
- 删已合并分支：`git branch -d 实验`（只删指针，提交历史上还在）。
- 看关系图：`git log --oneline --graph`，用 `*`、`|`、`/`、`\` 画出分叉和合并。

**【我的提问】**
- 图形化历史是什么玩意？→ 不是软件界面，是终端里的字符版分支关系图。

> 🔜 **进阶（以后学）**：远程分支、Pull Request、rebase、合并策略

## 6. 撤销的三种方式

- `git restore 文件`：把工作区恢复成最近一次提交；丢弃**未提交**改动。不在 log 留记录；从没 add 过的内容找不回。
- `git restore --staged 文件`：取消暂存。
- `git revert HEAD`：新建一条反向提交来抵销旧提交；**留痕迹、不改写历史、安全**；适合已推送。
- `git reset --hard HEAD~1`：分支指针往回拨、那条提交从历史消失；**危险**，只适合本地未推送。
- `git reflog`：记录 HEAD 的每次移动，`reset --hard` 后一般能靠它找回（默认可保留约 30~90 天，之后可能被清理）；没提交过的改动救不了。

**【我的提问】**
- restore 和 revert 会留下痕迹吗？→ restore 不留历史记录；revert 会多一条提交。
- 这样能叫撤回吗？→ revert 撤的是内容效果，不是抹掉历史。
- reset 都能找回啊？→ 多数情况能，但有时限，而且只限提交过的内容。

> 🔜 **进阶（以后学）**：交互式 rebase、`reset --soft/--mixed` 区别、stash、reflog 恢复演练

## 7. 连上 GitHub

1. 在 GitHub 上建**空仓库**（不要勾 README/.gitignore/license，避免和本地冲突）。
2. 仓库地址形如 `https://github.com/用户名/仓库名.git`：https 协议 + GitHub 账号/仓库名 + `.git`。它是 Git 客户端用的端点（Git Smart HTTP：`GET info/refs` 询问分支、`POST git-receive-pack` 上传对象），不是普通网页；首次会要求登录授权。
3. 连接：`git remote add origin 地址`；核对：`git remote -v`。
4. 地址里仓库名打错：`git remote set-url origin 正确地址`（还没 push 就不会坏）。
5. 首次推送：`git push -u origin master`（`-u` 记住上游，以后直接 `git push`）。
6. 远程改过文件后拉回本地：`git pull`（相当于 fetch + merge）。
7. `origin/master` 是**远程跟踪分支**，本地保存的远程快照，不是能切换的分支；`git status` 用它告诉你 ahead/behind。
8. 看本地比远程多几个提交：`git log origin/master..master --oneline`。

**【我的提问】**
- 这个地址是什么意思，拿来干嘛，我对 HTTP 略有了解。→ 见上。
- 仓库名输错了咋整（PowerShell 里 remote 地址打错）？→ `set-url`。
- 这两条命令啥意思？→ `remote set-url` 改地址、`remote -v` 查看确认。
- 怎么看出来多几个提交？→ `origin/master..master` 或 `git status`。
- origin/master 是什么东西？→ 远程跟踪分支/快照。

> 🔜 **进阶（以后学）**：Fork + Pull Request、远程分支、tag 标签、仓库协作权限

## 8. 忽略文件与冲突

**`.gitignore`**：告诉 Git 哪些文件不用管。`Set-Content .gitignore "*.log"` 后，`.log` 文件不出现在 `git status` 里；把 `.gitignore` 也提交上去。

**冲突**：两个分支改了同一行再合并，Git 不知道该听谁的，就会把两边都放进文件里：

```
<<<<<<< HEAD
master 上改的
=======
分支A 改的
>>>>>>> 分支A
```

- `<<<<<<<` 到 `=======` 之间：当前分支（master）的内容
- `=======` 到 `>>>>>>>` 之间：对方分支（分支A）的内容
- `git status` 显示 `Unmerged paths` / `both modified`，就是还没解决。
- **手动解决**：编辑文件成最终内容，把三种标记行**全部删掉**，保存 → `git add 文件` → `git commit -m "解决冲突"`。可以只留一边、两边都留、或两边都不留另写（内容你说了算）。
- 检查有没有删干净：`Select-String "^(<<<<<<<|=======|>>>>>>>)" 笔记.txt`（无输出即可）。
- 让 Git 替你选：`git checkout --ours 文件`（保留当前分支）或 `git checkout --theirs 文件`（保留对方），然后 add + commit；`git merge -X ours/theirs` 是合并时自动偏向一边；`git merge --abort` 取消合并。
- **实际最常用**：手动改（常是这段要 A、那段要 B）；`--ours/--theirs` 会把**整份文件**换成一边，只在确定时用。
- `git log --oneline --graph` 读法：最上面是合并提交，`|\` 分出两条线，`|/` 汇合；标 `origin/master` 的位置以下的提交是远程已同步的。

**【我的提问】**
- 冲突文件改动规则是啥？怎样算改完，把 `>` `<` `=` 三种符号删完吗？
- 不能告诉 Git 选哪个分支的，让它帮我删吗？→ 可以，用 `--ours/--theirs` 等。
- 实际使用中哪种最常用？→ 手动改。
- 我两边都不留、另外改。→ 完全可以。
- 图形化历史 / 怎么看出多几个提交 / origin/master 分别是什么？

> 🔜 **进阶（以后学）**：`git rerere`、合并策略细节、PR 里的冲突解决、可视化冲突工具

## 9. 速查表

```text
# 配置
git config --global user.name "名字"
git config --global user.email "邮箱"

# 日常四步
git status
git add 文件
git commit -m "说明"
git push

# 看历史 / 对比
git log --oneline
git log --oneline --graph
git show HEAD~1:文件
git diff
git diff HEAD~1 HEAD

# 分支
git switch -c 分支名
git switch 主分支
git merge 分支名
git branch -d 分支名
git branch

# 撤销
git restore 文件
git revert --no-edit HEAD
git reset --hard HEAD~1
git reflog

# 远程
git remote add origin 地址
git remote -v
git remote set-url origin 地址
git push
git pull
```

## 10. 以后可学（暂缓）

- 远程分支 + Pull Request（团队协作）
- Fork 别人的项目 + 给开源提 PR
- tag 标签、stash 暂存
- 交互式 rebase、reflog 恢复

## 11. 实战复盘：HTTPS 推送失败 → 改走 SSH

推送笔记时遇到一次完整的网络排障，记录过程。

**现象**

- 先看到警告：`LF will be replaced by CRLF the next time Git touches it` —— 只是换行符提示，不是报错。
- 随后：`fatal: unable to access 'http://github.com/yd-8bit/git-practice.git/': Recv failure: Connection was reset`（连接被重置）。

**排查过程**

1. 测端口连通性：`Test-NetConnection github.com -Port 443` → **不通**；`ssh.github.com:443`、`api.github.com:443`、`github.com:22` → 通。
2. 查本机代理：系统未开代理，也没有代理进程。
3. 查 DNS：`github.com` 解析到 `57.155.223.240`（异常，正常应为 `140.82.x.x` / `20.205.x.x`）。
4. 用真实 GitHub IP 测 HTTPS：TCP 能连，但 TLS 握手被断（`curl` 返回 `000`）→ 说明 HTTPS 这条入口在当前网络下被干扰。

**为什么改 SSH**：Git 到 GitHub 有两条路 —— HTTPS（443 端口）和 SSH（22 端口，或备用 `ssh.github.com:443`）。HTTPS 被断，就换通的入口。

**SSH 配置步骤**

1. 生成密钥：`ssh-keygen -t ed25519`（默认路径、不设密码，回车三次）。生成 `~/.ssh/id_ed25519`（私钥，保密）和 `id_ed25519.pub`（公钥，可公开）。
2. 读公钥：`Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub`，整行复制。
3. 把公钥贴到 GitHub：Settings → SSH and GPG keys → New SSH key。当时网页打不开，改用手机浏览器打开 `https://github.com/settings/ssh/new` 添加。
4. 验证：`ssh -T git@github.com` → 返回 `Hi 用户名!` 即认证成功（首次问 `Are you sure...` 输 `yes`）。
5. 22 端口后来也超时（`Connection to 20.6.7.17 port 22: Connection timed out`），于是改为走备用入口：在 `~/.ssh/config` 写入

   ```text
   Host github.com
       HostName ssh.github.com
       Port 443
       User git
   ```

6. 把远程地址改成 SSH：`git remote set-url origin git@github.com:yd-8bit/git-practice.git`
7. `git push` 成功。

**顺带搞懂的概念**

- **HTTP / HTTPS / SSH**：HTTP 明文（80）；HTTPS 是 HTTP 加 TLS 加密（443），认证用账号/令牌；SSH 是加密的远程登录/传输协议（22），认证用密钥。Git 两种地址对应两种协议。
- **密钥对**：公钥给 GitHub 当“锁”，私钥留在本机开门；私钥别外传，公钥可公开。
- **私钥密码**：给私钥文件再加一层锁，防文件被拿走；个人电脑自用通常不设。
- **DNS 污染**：域名被解析到错误 IP，导致连不上或连错。
- **为什么国际出口常出事**：距离远丢包、出口带宽共享拥塞、跨境路由不稳定、对特定流量的干扰、DNS 污染。
- **SSH 更稳定吗**：不是协议本身更稳，而是**换到了没被断的路径**（`ssh.github.com:443`）；走 22 一样可能超时。

**经验**

- 遇到 `Connection was reset` 先测端口和 DNS，判断是“路不通”还是“Git 配错”，别死磕同一条路。
- 网页打不开时，添加公钥这种一次性操作可以借手机/其他网络完成。
- 以后 clone 仓库选 SSH 地址，才能复用这套密钥和 `~/.ssh/config`。

**【我的提问】**

- 为什么之前 push 成功、这次失败？→ 不是配置问题，是网络波动/入口被断。
- 到 GitHub 要经历什么？→ 电脑 → 路由器 → 运营商 → 国际出口/防火墙 → GitHub 服务器，中间还有 DNS、TCP、TLS。
- 为什么国际出口经常出事？→ 丢包、拥塞、路由、干扰、DNS 污染叠加。
- HTTP、HTTPS、SSH 有什么区别？→ 见上。
- 密钥保存位置要记吗、存的是什么？不设密码行吗、什么人需要设？→ 默认路径即可，存公钥+私钥；个人电脑可不设。
- SSH 是不是稳定得多？→ 是换路径带来的稳定，不是协议本身。
