# jenkins-learning 🚀

> Jenkins CI/CD 学习练手仓库 —— 从踩坑到跑通，记录真实的学习过程和实战经验。

## 这个仓库是什么

这是一个 Jenkins 学习练手仓库。我在学习 Jenkins 的过程中，发现网上的教程大多只讲"怎么做"，很少讲"为什么踩坑"和"踩了坑怎么解决"。所以我把自己的学习过程、踩过的坑、真实的心得体会都记录在这里，希望对你也有帮助。

仓库里的每个练习都可以直接跑起来，不是只看理论的笔记仓库。

---

## 目录

- [学习心得与体会](#学习心得与体会)
- [系统环境准备](#系统环境准备)
- [下载与安装部署](#下载与安装部署)
- [初始配置与插件管理](#初始配置与插件管理)
- [用户账户创建](#用户账户创建)
- [项目创建](#项目创建)
- [构建任务配置](#构建任务配置)
- [构建执行与监控](#构建执行与监控)
- [构建结果查看与分析](#构建结果查看与分析)
- [个人权限管理](#个人权限管理)
- [文件上传至 Jenkins](#文件上传至-jenkins)
- [常见问题排查](#常见问题排查)
- [学习资源](#学习资源)

---

## 学习心得与体会

### 1. Jenkins 上手比想象中容易，但精通很难

刚开始觉得 Jenkins 界面老旧、配置复杂，但跟着教程装完 Docker 版之后，10 分钟就能跑起第一个 Pipeline。真正难的是：怎么设计合理的流水线、怎么处理各种环境差异、怎么让团队协作顺畅。

> 💡 **体会**：别一上来就搞复杂的多分支流水线，先把最简单的 Build → Test → Deploy 跑通，再逐步加功能。

### 2. Pipeline as Code 是最重要的转变

以前在 Jenkins 界面上点来点去配置 Job，换台机器就全没了。改成 Jenkinsfile 之后，流水线跟着代码走，版本可控、可复现、可回滚。这个转变是学 Jenkins 最值得投入时间的地方。

> 💡 **体会**：哪怕一开始只用声明式 Pipeline 写个三行脚本，也比在界面上点配置强。养成习惯，所有流水线都用代码管理。

### 3. 插件是双刃剑

Jenkins 有 1800+ 插件，几乎什么都能接。但插件越多，升级越头疼，兼容性问题越多。我曾经因为一个插件版本不兼容导致整个 Jenkins 起不来。

> 💡 **体会**：只装必须的插件，定期清理不用的。升级前一定要在测试环境验证。

### 4. Credentials 管理不能偷懒

一开始我把密码直接写在 Jenkinsfile 里，后来意识到这些文件会进 Git 仓库，等于把密码公开了。Jenkins 自带的 Credentials 管理用起来很简单，没有理由不用。

> 💡 **体会**：`credentials()` 函数是第一件要学会的事，比写 Pipeline 还重要。

### 5. Docker 化是最佳实践

用 Docker 跑 Jenkins，环境干净、可复现、随时可以销毁重建。我之前在 Windows 上直接装 Jenkins，各种路径和权限问题折腾了两天。换成 Docker 之后，一条命令搞定。

> 💡 **体会**：学习阶段强烈建议用 Docker，别在本地环境折腾安装。

### 6. 构建失败不要慌，看日志

Jenkins 的构建日志是最重要的调试工具。90% 的问题都能从日志里找到原因。学会看日志、学会用 `echo` 打印关键变量，比记住所有语法都有用。

> 💡 **体会**：在 Pipeline 的关键步骤加 `echo`，把环境变量、路径、版本号都打出来，出问题时能省很多排查时间。

---

## 系统环境准备

### 版本兼容性要求

| 组件 | 最低版本 | 推荐版本 | 说明 |
|------|----------|----------|------|
| Jenkins | 2.426 | 最新 LTS | 2.426+ 要求 JDK 17 |
| JDK | 17 | 21 LTS | Jenkins 2.426 起不再支持 JDK 11 |
| Docker | 20.10+ | 最新稳定版 | 仅 Docker 安装方式需要 |
| Git | 2.30+ | 最新稳定版 | Pipeline 中 checkout 需要 |
| 浏览器 | Chrome 90+ / Firefox 90+ / Edge 90+ | 最新版 | Jenkins Web UI 访问 |

### Windows 环境准备

```powershell
# 检查 Java 版本（必须 17+）
java -version

# 如果没有 Java，用 winget 安装 JDK 21
winget install Microsoft.OpenJDK.21

# 检查 Git
git --version

# 如果没有 Git
winget install Git.Git

# 检查 Docker（可选）
docker --version

# 如果没有 Docker Desktop
winget install Docker.DockerDesktop
```

> ⚠️ **Windows 特殊注意**：
> - 安装 JDK 后需要手动配置 `JAVA_HOME` 环境变量：`系统属性 → 高级 → 环境变量 → 新建 → 变量名 JAVA_HOME，变量值为 JDK 安装路径`
> - 将 `%JAVA_HOME%\bin` 添加到 `Path` 环境变量
> - Docker Desktop 安装后需要重启电脑，并确保 WSL2 已启用

### macOS 环境准备

```bash
# 安装 Homebrew（如果没有）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 JDK 21
brew install openjdk@21

# 配置 JAVA_HOME（zsh）
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 21)' >> ~/.zshrc
source ~/.zshrc

# 验证
java -version

# 安装 Git
brew install git

# 安装 Docker Desktop（可选）
brew install --cask docker
```

> ⚠️ **macOS 特殊注意**：
> - Apple Silicon (M1/M2/M3) Mac 安装 Docker Desktop 后默认使用 ARM 架构，Jenkins 官方镜像支持 ARM64
> - Homebrew 安装的 JDK 路径通常在 `/opt/homebrew/opt/openjdk@21/`（Apple Silicon）或 `/usr/local/opt/openjdk@21/`（Intel）
> - macOS 可能需要允许 Docker Desktop 在"系统偏好设置 → 安全性与隐私"中运行

### Linux (Ubuntu/Debian) 环境准备

```bash
# 更新包索引
sudo apt-get update

# 安装 JDK 21
sudo apt-get install -y openjdk-21-jdk

# 配置 JAVA_HOME
echo 'export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64' >> ~/.bashrc
source ~/.bashrc

# 验证
java -version

# 安装 Git
sudo apt-get install -y git

# 安装 Docker（可选）
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
# 重新登录使 docker 组生效
```

### Linux (CentOS/RHEL) 环境准备

```bash
# 安装 JDK 21
sudo yum install -y java-21-openjdk-devel

# 配置 JAVA_HOME
echo 'export JAVA_HOME=/usr/lib/jvm/java-21-openjdk' >> ~/.bashrc
source ~/.bashrc

# 安装 Git
sudo yum install -y git

# 安装 Docker（可选）
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y docker-ce docker-ce-cli containerd.io
sudo systemctl start docker
sudo systemctl enable docker
```

> ⚠️ **Linux 特殊注意**：
> - CentOS/RHEL 7 已停止维护，建议使用 CentOS Stream 9 或 Rocky Linux 9
> - 防火墙需开放 8080 端口：`sudo ufw allow 8080`（Ubuntu）或 `sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload`（CentOS）
> - SELinux 可能影响 Jenkins 运行，排查问题时可临时关闭：`sudo setenforce 0`

---

## 下载与安装部署

### 方式一：Docker 安装（三大平台通用，强烈推荐）

这是我最推荐的方式，无论什么操作系统都一样简单：

```bash
docker run -d \
  --name jenkins \
  --restart=on-failure \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

获取初始管理员密码：

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

> 💡 **心得**：`--restart=on-failure` 确保容器异常退出后自动重启。生产环境建议用 `--restart=always`。

**Docker 常用管理命令**：

```bash
# 查看运行状态
docker ps

# 查看日志
docker logs -f jenkins

# 停止 Jenkins
docker stop jenkins

# 启动 Jenkins
docker start jenkins

# 重启 Jenkins
docker restart jenkins

# 删除容器（数据在 jenkins_home 卷中不会丢失）
docker rm -f jenkins

# 备份数据
docker run --rm -v jenkins_home:/source -v $(pwd):/backup alpine tar czf /backup/jenkins-backup.tar.gz -C /source .
```

### 方式二：Windows 本地安装

**步骤 1**：下载安装包

访问 https://www.jenkins.io/download/ 下载 Windows 版安装包（`.msi` 或 `.war`）

**步骤 2**：MSI 安装包方式

1. 双击 `jenkins.msi` 运行安装向导
2. 选择安装路径（默认 `C:\Program Files\Jenkins`）
3. 选择端口号（默认 8080）
4. 选择服务运行方式（推荐以 Local System 账户运行）
5. 安装完成后自动启动 Jenkins 服务

**步骤 3**：WAR 包方式

```powershell
# 下载 jenkins.war
Invoke-WebRequest -Uri https://get.jenkins.io/war-stable/latest/jenkins.war -OutFile jenkins.war

# 前台启动
java -jar jenkins.war --httpPort=8080

# 后台启动（使用 Start-Process）
Start-Process -FilePath "java" -ArgumentList "-jar","jenkins.war","--httpPort=8080" -WindowStyle Hidden
```

**Windows 服务管理**：

```powershell
# 查看服务状态
Get-Service jenkins

# 启动服务
Start-Service jenkins

# 停止服务
Stop-Service jenkins

# 重启服务
Restart-Service jenkins

# 设置开机自启
Set-Service -Name jenkins -StartupType Automatic

# 查看服务配置
Get-WmiObject Win32_Service -Filter "Name='jenkins'"
```

> ⚠️ **Windows 踩坑**：
> - MSI 安装后 Jenkins 以 Windows 服务运行，日志在 `C:\Program Files\Jenkins\jenkins.out.log`
> - 如果 8080 端口被占用，修改 `C:\Program Files\Jenkins\jenkins.xml` 中的 `--httpPort` 参数
> - Windows 防火墙可能阻止外部访问，需要添加入站规则放行 8080 端口

### 方式三：macOS Homebrew 安装

```bash
# 安装 Jenkins LTS
brew install jenkins-lts

# 启动服务
brew services start jenkins-lts

# 查看服务状态
brew services info jenkins-lts

# 重启服务
brew services restart jenkins-lts

# 停止服务
brew services stop jenkins-lts
```

**配置文件路径**：

| 文件 | 路径 |
|------|------|
| 配置目录 | `/usr/local/var/jenkins`（Intel）或 `/opt/homebrew/var/jenkins`（Apple Silicon） |
| 日志文件 | `/usr/local/var/log/jenkins/jenkins.log` 或 `/opt/homebrew/var/log/jenkins/jenkins.log` |
| WAR 包 | `/usr/local/opt/jenkins-lts/libexec/jenkins.war` 或 `/opt/homebrew/opt/jenkins-lts/libexec/jenkins.war` |
| 服务配置 | `~/Library/LaunchAgents/homebrew.mxcl.jenkins-lts.plist` |

**修改端口**：

```bash
# 编辑 plist 配置
nano ~/Library/LaunchAgents/homebrew.mxcl.jenkins-lts.plist

# 找到 --httpPort=8080 改为你需要的端口
# 修改后重启服务
brew services restart jenkins-lts
```

> ⚠️ **macOS 踩坑**：
> - Homebrew 安装的 Jenkins 以当前用户身份运行，不是 root
> - 如果 macOS 升级后 Jenkins 启动失败，重新 `brew reinstall jenkins-lts`
> - plist 文件修改后需要 `brew services restart` 才能生效

### 方式四：Linux (Ubuntu/Debian) APT 安装

```bash
# 添加 Jenkins 仓库密钥
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

# 添加 Jenkins 仓库
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# 安装 Jenkins
sudo apt-get update
sudo apt-get install -y jenkins
```

**服务管理**：

```bash
# 启动
sudo systemctl start jenkins

# 停止
sudo systemctl stop jenkins

# 重启
sudo systemctl restart jenkins

# 查看状态
sudo systemctl status jenkins

# 设置开机自启
sudo systemctl enable jenkins

# 查看日志
sudo journalctl -u jenkins -f
```

**配置文件路径**：

| 文件 | 路径 |
|------|------|
| 配置文件 | `/etc/default/jenkins` |
| WAR 包 | `/usr/share/java/jenkins.war` |
| 主目录 | `/var/lib/jenkins` |
| 日志目录 | `/var/log/jenkins/` |

**修改端口**：

```bash
# 编辑配置文件
sudo nano /etc/default/jenkins

# 找到 HTTP_PORT=8080 改为你需要的端口
# 修改后重启
sudo systemctl restart jenkins
```

### 方式五：Linux (CentOS/RHEL) YUM 安装

```bash
# 添加 Jenkins 仓库
sudo wget -O /etc/yum.repos.d/jenkins.repo \
  https://pkg.jenkins.io/redhat-stable/jenkins.repo

# 导入密钥
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

# 安装 Jenkins
sudo yum install -y jenkins
```

**服务管理**（与 Ubuntu 相同，使用 systemctl）：

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins
```

**配置文件路径**：

| 文件 | 路径 |
|------|------|
| 配置文件 | `/etc/sysconfig/jenkins` |
| WAR 包 | `/usr/lib/jenkins/jenkins.war` |
| 主目录 | `/var/lib/jenkins` |
| 日志目录 | `/var/log/jenkins/` |

---

## 初始配置与插件管理

### 首次启动配置

无论哪种安装方式，首次启动后都要走这个流程：

**步骤 1**：浏览器访问 `http://localhost:8080`

**步骤 2**：输入初始管理员密码

| 安装方式 | 密码文件路径 |
|----------|-------------|
| Docker | `docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword` |
| Windows MSI | `C:\Program Files\Jenkins\secrets\initialAdminPassword` |
| Windows WAR | 控制台输出中查找 |
| macOS Homebrew | `/usr/local/var/jenkins/secrets/initialAdminPassword` 或 `/opt/homebrew/var/jenkins/secrets/initialAdminPassword` |
| Linux | `/var/lib/jenkins/secrets/initialAdminPassword` |

**步骤 3**：选择插件安装方式

- **Install suggested plugins**（安装推荐插件）：新手选这个，包含常用插件
- **Select plugins to install**（自定义安装）：有经验后选这个，只装需要的

**步骤 4**：创建管理员账户

填写用户名、密码、全名、邮箱。建议不要用 admin 作为日常账户。

**步骤 5**：配置 Jenkins URL

默认 `http://localhost:8080`，如果从其他机器访问需要改成实际 IP 或域名。

### 插件管理

**进入插件管理页面**：`Manage Jenkins → Plugins`

**安装插件**：

1. 切换到 **Available plugins** 标签
2. 搜索插件名称
3. 勾选后点击 **Install without restart** 或 **Download now and install after restart**

**推荐安装的插件**：

| 插件 | 用途 | 是否必装 |
|------|------|----------|
| Git | Git 仓库集成 | ✅ 必装 |
| GitHub Integration | GitHub Webhook 触发 | ✅ 必装 |
| Pipeline | 流水线核心支持 | ✅ 必装 |
| Credentials Binding | 凭据管理 | ✅ 必装 |
| Role-Based Strategy | 基于角色的权限控制 | ✅ 必装 |
| NodeJS | Node.js 环境支持 | 按需 |
| Docker Pipeline | Docker 流水线支持 | 按需 |
| Kubernetes | K8s 集群部署 | 按需 |
| Blue Ocean | 现代化 Pipeline 可视化 | 推荐装 |
| Email Extension | 邮件通知 | 按需 |
| Slack | Slack 通知 | 按需 |
| SonarQube | 代码质量检查 | 按需 |
| Localization: Chinese (Simplified) | 中文界面 | 推荐装 |

**更新插件**：

1. `Manage Jenkins → Plugins → Updates`
2. 勾选需要更新的插件
3. 点击 **Download now and install after restart**

> ⚠️ **踩坑提醒**：更新插件前先备份 Jenkins 数据。插件之间可能有依赖关系，建议一次只更新一个插件，确认没问题再更新下一个。

**手动安装插件（离线环境）**：

1. 从 https://plugins.jenkins.io/ 下载 `.hpi` 文件
2. `Manage Jenkins → Plugins → Advanced → Deploy Plugin`
3. 上传 `.hpi` 文件
4. 重启 Jenkins

---

## 用户账户创建

### 创建新用户

**步骤 1**：`Manage Jenkins → Security → Users`

**步骤 2**：点击 **Create User**

**步骤 3**：填写用户信息

| 字段 | 说明 | 示例 |
|------|------|------|
| Username | 登录用户名，创建后不可修改 | `zhangsan` |
| Password | 登录密码 | 至少 8 位，含大小写字母和数字 |
| Confirm Password | 确认密码 | 同上 |
| Full Name | 显示名称 | `张三` |
| Email Address | 邮箱地址 | `zhangsan@example.com` |

**步骤 4**：点击 **Create User**

### 修改用户信息

1. 点击右上角用户名 → **Configure**
2. 可修改：Full Name、Email、Password、API Token
3. 点击 **Save**

### 生成 API Token

API Token 用于脚本调用 Jenkins API，不用暴露真实密码：

1. 点击右上角用户名 → **Configure**
2. 找到 **API Token** 区域
3. 点击 **Add new Token**
4. 输入名称（如 `ci-script`），点击 **Generate**
5. **立即复制保存**，页面关闭后无法再查看

```bash
# 使用 API Token 调用 Jenkins API
curl -u zhangsan:你的API_TOKEN http://localhost:8080/api/json
```

### 密码策略设置

Jenkins 默认没有密码复杂度要求，需要通过配置强化：

1. `Manage Jenkins → Security → Security RealM`
2. 确保选择 **Jenkins' own user database**
3. 安装 **Matrix Authorization Strategy Plugin** 后可配合使用

> 💡 **安全建议**：
> - 密码至少 8 位，包含大小写字母、数字和特殊字符
> - 定期更换密码（建议 90 天）
> - 禁用默认 admin 账户或设置强密码
> - 启用 **Logged-in users can do anything** 或更严格的授权策略

---

## 项目创建

### 自由风格项目（Freestyle Project）

适合简单任务，不需要写代码，全程界面配置。

**步骤 1**：Jenkins 首页 → **New Item**

**步骤 2**：输入项目名称（如 `my-first-job`），选择 **Freestyle project**

**步骤 3**：点击 **OK**

**步骤 4**：配置 General

| 配置项 | 说明 | 建议 |
|--------|------|------|
| Description | 项目描述 | 写清楚用途 |
| Discard old builds | 丢弃旧构建 | 勾选，保留 10-20 个 |
| This project is parameterized | 参数化构建 | 需要时勾选 |
| Throttle builds | 限制并发构建 | 按需 |

**步骤 5**：配置 Source Code Management（源码管理）

选择 **Git**：
- Repository URL：`https://github.com/gxfdev/jenkins-learning.git`
- Credentials：如果仓库是私有的，需要添加凭据
- Branch：`*/main`

**步骤 6**：配置 Build Triggers（构建触发器）

| 触发方式 | 说明 | 适用场景 |
|----------|------|----------|
| Trigger builds remotely | 通过 URL 触发 | 脚本调用 |
| Build after other projects are built | 上游项目构建后触发 | 项目依赖 |
| Build periodically | 定时构建 | 定期任务 |
| Poll SCM | 轮询代码变更 | 无法配置 Webhook 时 |
| GitHub hook trigger | GitHub Webhook 触发 | 推荐 |

**步骤 7**：配置 Build Steps（构建步骤）

选择 **Execute shell**（Linux/macOS/Docker）或 **Execute Windows batch command**：

```bash
# Linux/macOS
echo "Current directory: $(pwd)"
echo "Files: $(ls -la)"
echo "Building..."
npm install
npm run build
```

```powershell
REM Windows
echo Current directory: %CD%
echo Building...
call npm install
call npm run build
```

**步骤 8**：配置 Post-build Actions（构建后操作）

常用操作：
- **Archive the artifacts**：归档构建产物
- **Publish JUnit test result report**：发布测试报告
- **E-mail Notification**：邮件通知
- **Delete workspace when build is done**：构建完成后清理工作空间

**步骤 9**：点击 **Save**

### 流水线项目（Pipeline Project）

适合复杂流程，用代码定义构建过程，可版本控制。

**步骤 1**：Jenkins 首页 → **New Item**

**步骤 2**：输入项目名称（如 `my-pipeline`），选择 **Pipeline**

**步骤 3**：点击 **OK**

**步骤 4**：配置 Pipeline 定义方式

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| Pipeline script | 直接在页面写脚本 | 快速测试 |
| Pipeline script from SCM | 从代码仓库读取 Jenkinsfile | 推荐，生产环境必用 |

**方式 A：Pipeline script（快速测试）**

在脚本框中直接写：

```groovy
pipeline {
    agent any
    stages {
        stage('Hello') {
            steps {
                echo 'Hello World!'
            }
        }
    }
}
```

**方式 B：Pipeline script from SCM（推荐）**

| 配置项 | 值 |
|--------|-----|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/gxfdev/jenkins-learning.git` |
| Credentials | 按需选择 |
| Branch | `*/main` |
| Script Path | `Jenkinsfile` |

**步骤 5**：点击 **Save**

### 多分支流水线（Multibranch Pipeline）

自动发现仓库中的分支和 PR，为每个分支创建独立的 Pipeline。

**步骤 1**：Jenkins 首页 → **New Item**

**步骤 2**：输入项目名称，选择 **Multibranch Pipeline**

**步骤 3**：配置 Branch Sources

- Add source → GitHub
- 填入仓库 URL 和凭据
- 配置需要发现的分支策略

**步骤 4**：配置 Scan Multibranch Pipeline Triggers

- 勾选 **Periodically if not otherwise run**
- 设置间隔（如 5 分钟）

**步骤 5**：点击 **Save**，Jenkins 自动扫描并创建流水线

---

## 构建任务配置

### Pipeline 语法详解

#### 声明式 Pipeline（推荐）

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'my-app'
        VERSION = '1.0.0'
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        ansiColor('xterm')
    }

    parameters {
        string(name: 'ENV', defaultValue: 'dev', description: '部署环境')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: '是否跳过测试')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Test') {
            when {
                expression { params.SKIP_TESTS == false }
            }
            steps {
                sh 'npm run test:ci'
            }
            post {
                always {
                    junit 'coverage/junit.xml'
                }
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                echo "Deploying to ${params.ENV}..."
                sh "echo 'Deploy ${APP_NAME}:${VERSION} to ${params.ENV}'"
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        always {
            cleanWs()
        }
    }
}
```

> 💡 **心得**：`options` 里的 `timeout` 和 `buildDiscarder` 一定要加。不加 timeout，构建卡住了能挂一天；不加 buildDiscarder，磁盘迟早撑爆。

#### 脚本式 Pipeline

```groovy
node {
    try {
        stage('Build') {
            sh 'make build'
        }
        stage('Test') {
            parallel(
                unit: { sh 'make test-unit' },
                integration: { sh 'make test-integration' }
            )
        }
    } catch (e) {
        mail to: 'team@example.com',
             subject: "Build failed: ${env.JOB_NAME}",
             body: "Check console output: ${env.BUILD_URL}"
        throw e
    }
}
```

#### 常用指令对比

| 指令 | 声明式 | 脚本式 | 说明 |
|------|--------|--------|------|
| `agent` | ✅ | ❌（用 `node`） | 指定执行节点 |
| `environment` | ✅ | ❌（用 `env`） | 环境变量 |
| `options` | ✅ | ❌ | 流水线选项 |
| `when` | ✅ | ❌（用 `if`） | 条件执行 |
| `post` | ✅ | ❌（用 `try/catch`） | 后置处理 |
| `parallel` | ✅ | ✅ | 并行执行 |
| `parameters` | ✅ | ❌ | 参数化构建 |

> 💡 **我的选择**：90% 的场景用声明式就够了。只有需要写复杂条件判断或循环时才用脚本式。

### Credentials 配置

**添加凭据**：`Manage Jenkins → Credentials → System → Global credentials → Add Credentials`

| 类型 | 适用场景 | 示例 |
|------|----------|------|
| Username with password | 用户名密码认证 | Git 仓库、Docker Registry |
| SSH Username with private key | SSH 密钥认证 | Git 仓库、远程服务器 |
| Secret text | 单个密钥 | API Token、Webhook Secret |
| Secret file | 密钥文件 | K8s kubeconfig、证书文件 |

**在 Pipeline 中使用凭据**：

```groovy
environment {
    DOCKER_CREDS = credentials('docker-registry-id')
}

steps {
    sh "echo ${DOCKER_CREDS_PSW} | docker login -u ${DOCKER_CREDS_USR} --password-stdin"
}
```

> ⚠️ **安全提醒**：`credentials()` 返回的密码变量在日志中会自动显示为 `****`，这是 Jenkins 的安全机制，不要尝试绕过。

---

## 构建执行与监控

### 手动触发构建

1. 进入项目页面
2. 点击 **Build Now**（自由风格项目）或 **Build with Parameters**（参数化 Pipeline）
3. 构建队列中可以看到任务排队情况

### 远程触发构建

**前提**：项目配置中勾选 **Trigger builds remotely**，设置 Token

```bash
curl -X POST "http://localhost:8080/job/my-job/build?token=MY_TOKEN" \
  --user zhangsan:API_TOKEN

# 带参数触发
curl -X POST "http://localhost:8080/job/my-pipeline/buildWithParameters?token=MY_TOKEN&ENV=prod" \
  --user zhangsan:API_TOKEN
```

### 构建监控

**方式一：Jenkins 经典界面**

- 项目页面左侧 **Build History** 查看构建列表
- 点击构建编号查看详情
- 红色 = 失败，蓝色 = 成功，黄色 = 不稳定，灰色 = 中止

**方式二：Blue Ocean**

1. 安装 Blue Ocean 插件
2. 点击左侧 **Open Blue Ocean**
3. 可视化查看 Pipeline 执行过程，每个 Stage 用不同颜色标识

**方式三：构建状态 API**

```bash
# 获取最后一次构建状态
curl -s "http://localhost:8080/job/my-job/lastBuild/api/json" \
  --user zhangsan:API_TOKEN | python3 -m json.tool

# 只获取构建结果
curl -s "http://localhost:8080/job/my-job/lastBuild/api/json?tree=result" \
  --user zhangsan:API_TOKEN
```

### 构建超时处理

在 Pipeline 中设置超时：

```groovy
options {
    timeout(time: 15, unit: 'MINUTES')
}

// 或对单个 Stage 设置
stage('Long Running Task') {
    steps {
        timeout(time: 30, unit: 'MINUTES') {
            sh './run-long-task.sh'
        }
    }
}
```

---

## 构建结果查看与分析

### 查看构建日志

1. 进入项目页面 → 点击构建编号（如 `#15`）
2. 点击 **Console Output** 查看完整日志
3. 日志中搜索关键词定位问题

**通过 API 获取日志**：

```bash
curl "http://localhost:8080/job/my-job/15/consoleText" \
  --user zhangsan:API_TOKEN
```

### 查看测试报告

1. 构建详情页 → **Test Result** 查看测试汇总
2. 可查看失败测试的详细堆栈信息

### 查看构建产物

1. 构建详情页 → 查找构建产物列表
2. 点击文件名下载

### 构建趋势分析

- 项目页面 → **Build History** 查看构建趋势图
- 安装 **Build Graph View Plugin** 可查看更直观的构建趋势

### 构建失败分析流程

```
构建失败
  ↓
查看 Console Output，找到红色 ERROR 或 FAILED
  ↓
判断失败阶段（Checkout / Build / Test / Deploy）
  ↓
┌─ Checkout 失败 → 检查仓库地址、凭据、网络
├─ Build 失败 → 检查依赖、编译环境、代码语法
├─ Test 失败 → 查看测试报告，定位失败用例
└─ Deploy 失败 → 检查目标环境、凭据、产物路径
  ↓
修复问题 → 重新构建
```

---

## 个人权限管理

### Jenkins 权限体系概述

Jenkins 的权限控制分为两层：

1. **认证（Authentication）**：确认"你是谁"
2. **授权（Authorization）**：确认"你能做什么"

### 安全领域（Security Realm）配置

`Manage Jenkins → Security → Security Realm`

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| Jenkins' own user database | Jenkins 自带用户管理 | 小团队、学习阶段 |
| LDAP | 对接企业 LDAP/AD | 企业环境 |
| Active Directory | 对接 Windows AD | Windows 域环境 |
| GitHub Authentication | 用 GitHub 账号登录 | 开源项目 |

### 授权策略（Authorization）配置

`Manage Jenkins → Security → Authorization`

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| Anyone can do anything | 任何人可以做任何事 | 仅测试环境 |
| Legacy mode | 旧版权限模式 | 不推荐 |
| Logged-in users can do anything | 登录用户可以做任何事 | 小团队 |
| Matrix-based security | 矩阵式权限控制 | 中型团队 |
| Project-based Matrix Authorization Strategy | 项目级矩阵权限 | 大型团队 |

### 基于角色的访问控制（RBAC）

这是最推荐的权限管理方式，需要安装 **Role-Based Strategy Plugin**。

#### 安装插件

1. `Manage Jenkins → Plugins → Available plugins`
2. 搜索 **Role-Based Strategy**
3. 安装并重启 Jenkins

#### 配置 RBAC

**步骤 1**：启用角色策略

1. `Manage Jenkins → Security → Authorization`
2. 选择 **Role-Based Strategy**
3. 点击 **Save**

**步骤 2**：管理角色

`Manage Jenkins → Manage Roles`

**角色类型**：

| 角色类型 | 说明 | 示例 |
|----------|------|------|
| Global roles | 全局角色，对所有项目生效 | `admin`、`developer`、`viewer` |
| Project roles | 项目角色，按项目名模式匹配 | `frontend-*`、`backend-*` |
| Slave roles | 节点角色，控制 Agent 访问 | `linux-agent`、`windows-agent` |

#### 标准角色权限定义

**系统管理员（admin）**

| 权限 | 勾选 |
|------|------|
| Overall/Administer | ✅ |
| Overall/Read | ✅ |
| Overall/SystemRead | ✅ |
| Credentials | 全部 ✅ |
| Agent | 全部 ✅ |
| Job | 全部 ✅ |
| Run | 全部 ✅ |
| View | 全部 ✅ |
| SCM | 全部 ✅ |

**项目管理员（project-admin）**

| 权限 | 勾选 |
|------|------|
| Overall/Read | ✅ |
| Credentials/View | ✅ |
| Credentials/Create | ✅ |
| Credentials/Update | ✅ |
| Credentials/Delete | ✅ |
| Job/Build | ✅ |
| Job/Cancel | ✅ |
| Job/Configure | ✅ |
| Job/Create | ✅ |
| Job/Delete | ✅ |
| Job/Read | ✅ |
| Job/Workspace | ✅ |
| Run/Delete | ✅ |
| Run/Update | ✅ |
| View/Create | ✅ |
| View/Configure | ✅ |
| View/Delete | ✅ |
| SCM/Tag | ✅ |

**开发人员（developer）**

| 权限 | 勾选 |
|------|------|
| Overall/Read | ✅ |
| Credentials/View | ✅ |
| Job/Build | ✅ |
| Job/Cancel | ✅ |
| Job/Read | ✅ |
| Job/Workspace | ✅ |
| Run/Update | ✅ |
| SCM/Tag | ✅ |

**测试人员（tester）**

| 权限 | 勾选 |
|------|------|
| Overall/Read | ✅ |
| Job/Build | ✅ |
| Job/Read | ✅ |
| Job/Workspace | ✅ |
| Run/Replay | ✅ |

**访客（viewer）**

| 权限 | 勾选 |
|------|------|
| Overall/Read | ✅ |
| Job/Read | ✅ |

#### 项目角色配置

项目角色通过正则表达式匹配项目名称：

| 角色名 | Pattern | 说明 |
|--------|---------|------|
| `frontend-dev` | `frontend-.*` | 匹配所有 frontend- 开头的项目 |
| `backend-dev` | `backend-.*` | 匹配所有 backend- 开头的项目 |
| `devops` | `.*` | 匹配所有项目 |

**步骤 3**：分配角色给用户

`Manage Jenkins → Assign Roles`

1. 在 **Global roles** 区域，为每个用户分配全局角色
2. 在 **Project roles** 区域，为每个用户分配项目角色
3. 点击 **Save**

**示例分配**：

| 用户 | Global 角色 | Project 角色 |
|------|-------------|-------------|
| admin | admin | （无需额外分配） |
| zhangsan | developer | frontend-dev |
| lisi | developer | backend-dev |
| wangwu | tester | frontend-dev, backend-dev |
| guest | viewer | （无需额外分配） |

#### 权限继承关系

```
Global roles（全局角色）
  ├── 对所有项目生效
  ├── 优先级最低，项目角色可覆盖
  │
  ├── Project roles（项目角色）
  │     ├── 只对匹配的项目生效
  │     ├── Pattern 使用正则表达式
  │     └── 多个项目角色权限取并集
  │
  └── Slave roles（节点角色）
        ├── 控制对 Agent 的访问
        └── 用于分布式构建场景
```

> 💡 **心得**：权限取并集意味着如果一个用户同时属于 `developer` 和 `tester` 两个角色，他拥有的权限是两个角色权限的合集，不是交集。

### 权限管理安全最佳实践

#### 1. 最小权限原则

- 只分配完成工作所需的最小权限
- 新用户默认分配 `viewer` 角色，按需提升
- 避免使用 `admin` 角色作为日常操作账户

#### 2. 定期权限审计

**审计流程**：

```
每季度执行一次
  ↓
1. 导出当前权限配置（Manage Roles → 截图或导出配置）
2. 逐个检查用户角色分配是否合理
3. 检查是否有离职人员账户未删除
4. 检查是否有过度授权的账户
5. 整改发现的问题
6. 记录审计结果
```

**通过 Script Console 审计**（需要管理员权限）：

`Manage Jenkins → Script Console`

```groovy
import hudson.model.User
import com.michelin.cio.hudson.plugins.rolestrategy.RoleBasedAuthorizationStrategy
import jenkins.model.Jenkins

def authStrategy = Jenkins.instance.getAuthorizationStrategy()
if (authStrategy instanceof RoleBasedAuthorizationStrategy) {
    User.all.each { user ->
        def globalRoles = authStrategy.getGrantedRoles(user.id)
        println "User: ${user.id} | Global Roles: ${globalRoles}"
    }
}
```

#### 3. 密码策略

- 密码至少 8 位，包含大小写字母、数字和特殊字符
- 定期更换密码（建议 90 天）
- 禁用默认 admin 账户或设置强密码
- 启用登录失败锁定（安装 **Login Lockout Plugin**）

#### 4. 其他安全措施

- ✅ 启用 HTTPS，避免明文传输凭据
- ✅ 限制 Jenkins 监听地址，不要暴露到公网
- ✅ 定期更新 Jenkins 和插件版本
- ✅ 使用 API Token 代替密码调用 API
- ✅ 审计 Script Console 的使用，只允许管理员访问
- ✅ 配置 CSRF Protection（默认已启用）

---

## 文件上传至 Jenkins

### 文件准备要求

#### 可上传的文件类型

| 文件类型 | 用途 | 示例 |
|----------|------|------|
| 配置文件 | 构建配置 | `settings.xml`、`.npmrc`、`kubeconfig` |
| 密钥文件 | 认证凭据 | SSH 私钥、SSL 证书、API 密钥 |
| 脚本文件 | 构建脚本 | `deploy.sh`、`init.sql` |
| 数据文件 | 测试数据 | `test-data.json`、`seed.sql` |
| 构建产物 | 归档文件 | `app.jar`、`dist.zip`、`docker-image.tar` |

#### 文件命名规范

- 使用小写字母、数字和连字符
- 避免空格和特殊字符
- 文件名体现用途：`prod-kubeconfig`、`staging-deploy-key`

### 方式一：通过 Credentials 上传文件

适用于密钥文件、配置文件等敏感文件。

**步骤 1**：`Manage Jenkins → Credentials → System → Global credentials → Add Credentials`

**步骤 2**：选择类型为 **Secret file**

**步骤 3**：点击 **Choose File**，选择本地文件

**步骤 4**：填写信息

| 字段 | 说明 | 示例 |
|------|------|------|
| Scope | 作用域 | Global（全局） |
| File | 文件 | 选择本地文件 |
| ID | 凭据唯一标识 | `prod-kubeconfig` |
| Description | 描述 | `生产环境 K8s 配置` |

**步骤 5**：点击 **Create**

**在 Pipeline 中使用**：

```groovy
pipeline {
    agent any
    stages {
        stage('Deploy') {
            steps {
                withCredentials([file(credentialsId: 'prod-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh "kubectl --kubeconfig ${KUBECONFIG} get pods"
                }
            }
        }
    }
}
```

> ⚠️ **安全提醒**：`withCredentials` 会在构建完成后自动清理临时文件，不要把文件内容 echo 到日志中。

### 方式二：通过 Pipeline 的 file 参数上传

适用于需要每次构建时上传不同文件的场景。

**步骤 1**：在 Pipeline 中定义 file 参数

```groovy
pipeline {
    agent any
    parameters {
        file(name: 'UPLOAD_FILE', description: '选择要上传的文件')
    }
    stages {
        stage('Process File') {
            steps {
                script {
                    def uploadedFile = params.UPLOAD_FILE
                    echo "上传的文件: ${uploadedFile}"
                    sh "cat ${uploadedFile}"
                }
            }
        }
    }
}
```

**步骤 2**：构建时点击 **Build with Parameters**，选择文件上传

> ⚠️ **注意**：file 参数上传的文件保存在构建的工作空间中，构建完成后可能被清理。

### 方式三：通过 Jenkins API 上传

适用于脚本自动化场景。

```bash
# 上传文件到 Jenkins（需要 Crumb 进行 CSRF 保护）
CRUMB=$(curl -s "http://localhost:8080/crumbIssuer/api/json" \
  --user zhangsan:API_TOKEN | python3 -c "import sys,json; print(json.load(sys.stdin)['crumb'])")

curl -X POST "http://localhost:8080/job/my-job/buildWithParameters" \
  --user zhangsan:API_TOKEN \
  -H "Jenkins-Crumb: ${CRUMB}" \
  -F "UPLOAD_FILE=@/path/to/local/file.txt"
```

### 方式四：通过 Workspace 直接放置

适用于非敏感文件，如构建脚本。

**Linux/macOS**：

```bash
# 直接复制到 Jenkins 工作空间
sudo cp deploy.sh /var/lib/jenkins/workspace/my-job/

# 修改文件所有者
sudo chown jenkins:jenkins /var/lib/jenkins/workspace/my-job/deploy.sh

# 添加执行权限
sudo chmod +x /var/lib/jenkins/workspace/my-job/deploy.sh
```

**Windows**：

```powershell
# 复制到 Jenkins 工作空间
Copy-Item deploy.sh "C:\Program Files\Jenkins\workspace\my-job\"

# 修改文件权限，确保 Jenkins 服务账户有读取权限
$acl = Get-Acl "C:\Program Files\Jenkins\workspace\my-job\deploy.sh"
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("LOCAL SERVICE","ReadAndExecute","Allow")
$acl.SetAccessRule($rule)
Set-Acl "C:\Program Files\Jenkins\workspace\my-job\deploy.sh" $acl
```

### 方式五：通过 Git 仓库管理

最推荐的方式，将文件纳入版本控制：

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Use Config') {
            steps {
                sh 'bash scripts/deploy.sh'
            }
        }
    }
}
```

### 文件上传安全验证步骤

上传文件后，务必进行以下安全检查：

1. **权限检查**：确认文件只有 Jenkins 用户可读写

```bash
# Linux/macOS
ls -la /var/lib/jenkins/workspace/my-job/deploy.sh
# 应显示 -rwxr-xr-x ... jenkins jenkins

# 检查文件不属于 root
stat -c "%U" /var/lib/jenkins/workspace/my-job/deploy.sh
# 应输出 jenkins
```

2. **内容检查**：确认文件不包含敏感信息

```bash
# 检查是否包含密码、密钥等
grep -iE "(password|secret|token|key)" /path/to/file
```

3. **完整性检查**：验证文件未被篡改

```bash
# 计算文件哈希
sha256sum /path/to/file
# 与源文件哈希对比
```

4. **凭据文件清理**：构建完成后清理临时凭据文件

```groovy
post {
    always {
        sh 'rm -f ${KUBECONFIG} || true'
    }
}
```

---

## 常见问题排查

### 1. Jenkins 启动后页面打不开

**现象**：Docker 容器在运行，但浏览器访问 8080 端口没反应。

**原因**：Jenkins 首次启动需要初始化插件，可能需要 2-3 分钟。

**解决**：看日志 `docker logs -f jenkins`，等到出现 `Jenkins is fully up and running` 再访问。

### 2. Pipeline 报 `program file could not be found`

**现象**：执行 `sh 'npm install'` 时报错。

**原因**：Jenkins Agent 上没装 Node.js，或者没在 Jenkins 全局工具里配置。

**解决**：安装 NodeJS 插件，在全局工具配置中添加 NodeJS，然后在 Pipeline 里用 `tools { nodejs 'NodeJS-18' }`。

### 3. Git Clone 超时或失败

**现象**：`checkout scm` 步骤一直卡住或报错。

**原因**：网络问题或仓库太大。

**解决**：用浅克隆加速：

```groovy
checkout([
    $class: 'GitSCM',
    branches: [[name: '*/main']],
    extensions: [
        [$class: 'CloneOption', timeout: 30, shallow: true, depth: 1]
    ],
    userRemoteConfigs: [[url: 'https://github.com/user/repo.git']]
])
```

### 4. 构建成功但部署失败，找不到构建产物

**现象**：Build 阶段编译出了文件，Deploy 阶段找不到。

**原因**：每个 `sh` 命令的工作目录可能不同，或者 `cleanWs()` 提前执行了。

**解决**：用 `dir('具体路径')` 明确指定工作目录，不要在中间步骤调用 `cleanWs()`。

### 5. Windows 上 sh 命令执行不了

**现象**：在 Windows 的 Jenkins 上，Pipeline 里的 `sh` 命令报错。

**原因**：Windows 没有 bash，`sh` 命令需要 Git Bash 或 WSL。

**解决**：Windows 上用 `bat` 代替 `sh`，或者安装 Git for Windows 后在 Jenkins 配置里指定 shell 路径。

```groovy
// 跨平台兼容写法
if (isUnix()) {
    sh 'npm install'
} else {
    bat 'npm install'
}
```

### 6. Credentials 在脚本式 Pipeline 中取不到值

**现象**：用 `credentials()` 取密码，输出是 `****`。

**原因**：这不是 bug，是 Jenkins 的安全机制，自动脱敏。

**解决**：不要尝试 echo 密码来调试，直接在需要的地方使用 `${CREDS_PSW}` 即可。

### 7. 权限不足导致构建失败

**现象**：构建时报 `Permission denied`。

**Linux 解决**：

```bash
# 检查 Jenkins 工作空间权限
ls -la /var/lib/jenkins/workspace/

# 修复权限
sudo chown -R jenkins:jenkins /var/lib/jenkins/workspace/
```

**Windows 解决**：

```powershell
# 检查 Jenkins 服务账户
Get-WmiObject Win32_Service -Filter "Name='jenkins'" | Select-Object StartName

# 给工作空间目录授权
icacls "C:\Program Files\Jenkins\workspace" /grant "LOCAL SERVICE:(OI)(CI)F"
```

### 8. 磁盘空间不足

```groovy
options {
    buildDiscarder(logRotator(
        numToKeepStr: '20',
        artifactNumToKeepStr: '5'
    ))
}
```

手动清理：

```bash
# Linux 查看磁盘占用
du -sh /var/lib/jenkins/*

# Docker 查看卷占用
docker system df

# 清理 Docker 无用资源
docker system prune -a
```

---

## 学习资源

### 官方资源

- [Jenkins 官方文档](https://www.jenkins.io/doc/)
- [Pipeline 语法参考](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Pipeline Steps 参考](https://www.jenkins.io/doc/pipeline/steps/)
- [Jenkins 插件市场](https://plugins.jenkins.io/)

### 推荐学习路径

```
入门 → 安装 Jenkins → 创建第一个 Job → 编写简单 Pipeline
  ↓
进阶 → 多分支流水线 → Shared Libraries → Master/Agent 分布式
  ↓
实战 → GitHub 集成 → Docker 构建 → K8s 部署 → 自动化测试
  ↓
高级 → 安全加固 → RBAC 权限管理 → 性能调优 → GitOps 实践
```

---

## License

MIT
