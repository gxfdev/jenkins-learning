# jenkins-learning 🚀

> Jenkins CI/CD 学习练手仓库 —— 从踩坑到跑通，记录真实的学习过程和实战经验。

## 这个仓库是什么

这是一个 Jenkins 学习练手仓库。我在学习 Jenkins 的过程中，发现网上的教程大多只讲"怎么做"，很少讲"为什么踩坑"和"踩了坑怎么解决"。所以我把自己的学习过程、踩过的坑、真实的心得体会都记录在这里，希望对你也有帮助。

仓库里的每个练习都可以直接跑起来，不是只看理论的笔记仓库。

---

## 目录

- [学习心得与体会](#学习心得与体会)
- [如何使用本仓库](#如何使用本仓库)
- [练手项目清单](#练手项目清单)
- [Jenkins 核心概念](#jenkins-核心概念)
- [安装与配置](#安装与配置)
- [Pipeline 详解](#pipeline-详解)
- [与 GitHub 集成](#与-github-集成)
- [实战场景](#实战场景)
- [踩坑记录](#踩坑记录)
- [最佳实践](#最佳实践)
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

## 如何使用本仓库

### 前置条件

- 安装 [Docker](https://www.docker.com/)（推荐）或 JDK 17+
- 有一个 GitHub 账号
- 基本的命令行操作能力

### 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/gxfdev/jenkins-learning.git
cd jenkins-learning

# 2. 用 Docker 启动 Jenkins（最简单的方式）
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts

# 3. 获取初始密码
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# 4. 打开浏览器访问 http://localhost:8080，输入密码完成初始化
```

### 仓库结构

```
jenkins-learning/
├── README.md                    # 你正在看的这个文件
├── exercises/                   # 练手项目目录
│   ├── 01-first-pipeline/       # 练习1：第一个 Pipeline
│   ├── 02-docker-build/         # 练习2：Docker 镜像构建
│   ├── 03-github-integration/   # 练习3：GitHub 集成
│   ├── 04-multibranch/          # 练习4：多分支流水线
│   └── 05-full-ci-cd/          # 练习5：完整 CI/CD 流程
├── scripts/                     # 辅助脚本
│   ├── start-jenkins.sh         # 一键启动 Jenkins
│   └── backup-jenkins.sh        # 备份 Jenkins 配置
├── shared-library/              # Shared Library 示例
│   ├── vars/
│   │   ├── standardPipeline.groovy
│   │   └── dockerBuild.groovy
│   └── README.md
└── .gitignore
```

### 练习怎么跑

每个练习目录下都有独立的 `README.md` 和 `Jenkinsfile`，按编号顺序做即可：

1. 打开对应练习目录
2. 阅读该目录下的 README，了解练习目标
3. 在 Jenkins 中创建 Pipeline Job，指向对应的 Jenkinsfile
4. 运行、观察、修改、再运行

> 💡 **建议**：不要直接复制粘贴，自己手写一遍 Jenkinsfile，印象更深。

---

## 练手项目清单

| # | 练习 | 难度 | 学到什么 |
|---|------|------|----------|
| 01 | [第一个 Pipeline](exercises/01-first-pipeline/) | ⭐ | Pipeline 基本结构、stages/steps、echo |
| 02 | [Docker 镜像构建](exercises/02-docker-build/) | ⭐⭐ | Docker Pipeline 插件、镜像构建推送 |
| 03 | [GitHub 集成](exercises/03-github-integration/) | ⭐⭐ | Webhook 触发、SCM 轮询、PR 构建 |
| 04 | [多分支流水线](exercises/04-multibranch/) | ⭐⭐⭐ | Multibranch Pipeline、分支策略 |
| 05 | [完整 CI/CD](exercises/05-full-ci-cd/) | ⭐⭐⭐⭐ | 从代码提交到自动部署的全流程 |

---

## Jenkins 核心概念

### Master / Agent 架构

```
┌─────────────┐       ┌─────────────┐
│   Master     │──────▶│   Agent 1   │
│  (调度中心)   │       │  (执行任务)  │
│              │──────▶│   Agent 2   │
└─────────────┘       └─────────────┘
```

- **Master**：负责调度任务、提供 Web UI、管理配置
- **Agent**：实际执行构建任务的节点，可以分布在不同机器上

> 💡 **我的理解**：学习阶段 Master 就够了，等构建任务多了再考虑加 Agent。别过早优化架构。

### Pipeline（流水线）

Pipeline 是 Jenkins 的核心，用代码定义整个构建流程：

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying...'
            }
        }
    }
}
```

### 关键术语

| 术语 | 说明 | 我的理解 |
|------|------|----------|
| **Job / Item** | Jenkins 中的一个任务 | 就是一个构建任务 |
| **Stage** | 流水线中的一个阶段 | 像"安装""测试""部署"这样的步骤 |
| **Step** | 阶段中的具体操作 | Stage 里面实际执行的命令 |
| **Workspace** | 构建任务的工作目录 | 每次构建的临时文件夹 |
| **Artifact** | 构建产出的文件 | 编译出来的 jar、镜像等成品 |
| **Credential** | 存储敏感信息 | 密码、密钥、Token 都存这里 |

---

## 安装与配置

### 方式一：Docker 安装（强烈推荐）

这是我用下来最省心的方式，避免了一堆环境问题：

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

首次启动后获取初始管理员密码：

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

> ⚠️ **踩坑提醒**：如果用 Windows Docker Desktop，确保 Docker 是 Linux 容器模式，不是 Windows 容器模式。我第一次就搞反了，Jenkins 起不来。

### 方式二：Windows 本地安装

如果不想用 Docker：

1. 安装 JDK 17+（Jenkins 2.426+ 要求）
2. 下载 [jenkins.war](https://www.jenkins.io/download/)
3. 运行：

```bash
java -jar jenkins.war --httpPort=8080
```

> ⚠️ **踩坑提醒**：Windows 上 Jenkins 的路径分隔符是 `\`，但 Pipeline 里写路径最好用 `/`，Groovy 都认。混用容易出问题。

### 方式三：Linux (Ubuntu/Debian) 安装

```bash
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install jenkins
```

### 初始化配置

1. 访问 `http://localhost:8080`
2. 输入初始管理员密码
3. 选择 **Install suggested plugins**（安装推荐插件）
4. 创建管理员账户
5. 配置 Jenkins URL

> 💡 **我的建议**：初始化时选推荐插件就行，后面需要什么再装。别一开始就装一堆，容易出兼容性问题。

---

## Pipeline 详解

### 声明式 Pipeline（推荐）

结构清晰，适合大多数场景，也是我日常用的最多的：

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
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm run test'
            }
            post {
                always {
                    junit 'reports/**/*.xml'
                }
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh "docker build -t ${APP_NAME}:${VERSION} ."
                sh "docker push ${APP_NAME}:${VERSION}"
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

### 脚本式 Pipeline

更灵活，适合复杂逻辑，但可读性差一些：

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

### 常用指令对比

| 指令 | 声明式 | 脚本式 | 说明 |
|------|--------|--------|------|
| `agent` | ✅ | ❌（用 `node`） | 指定执行节点 |
| `environment` | ✅ | ❌（用 `env`） | 环境变量 |
| `options` | ✅ | ❌ | 流水线选项 |
| `when` | ✅ | ❌（用 `if`） | 条件执行 |
| `post` | ✅ | ❌（用 `try/catch`） | 后置处理 |
| `parallel` | ✅ | ✅ | 并行执行 |

> 💡 **我的选择**：90% 的场景用声明式就够了。只有需要写复杂条件判断或循环时才用脚本式，而且尽量把脚本式代码封装在 Shared Library 里，保持 Jenkinsfile 简洁。

---

## 与 GitHub 集成

### 方式一：Webhook 触发（推荐）

这是最实时的方式，代码一推送就触发构建：

1. 在 Jenkins 安装 **GitHub Integration Plugin**
2. 在 Pipeline 中配置触发器：

```groovy
pipeline {
    agent any
    triggers {
        githubPush()
    }
    // ...
}
```

3. 在 GitHub 仓库 Settings → Webhooks → Add webhook：
   - Payload URL: `http://your-jenkins-url/github-webhook/`
   - Content type: `application/json`

> ⚠️ **踩坑提醒**：如果你的 Jenkins 在内网，GitHub 的 Webhook 打不进来。解决方案：用 ngrok 做内网穿透，或者用下面的 SCM 轮询方式。

### 方式二：GitHub Actions 联动

在 GitHub Actions 中触发 Jenkins 构建：

```yaml
name: Trigger Jenkins
on:
  push:
    branches: [main]
jobs:
  trigger:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Jenkins Job
        run: |
          curl -X POST "${{ secrets.JENKINS_URL }}/job/my-job/buildWithParameters" \
            --user "${{ secrets.JENKINS_USER }}:${{ secrets.JENKINS_TOKEN }}"
```

### 方式三：SCM 轮询（简单但不够实时）

```groovy
triggers {
    pollSCM('H/5 * * * *')
}
```

> 💡 **心得**：SCM 轮询适合 Webhook 配不通的情况，但会浪费资源。`H/5 * * * *` 表示每 5 分钟检查一次，`H` 是 Jenkins 的散列值，避免所有任务在同一时刻触发。

---

## 实战场景

### 场景一：前端项目自动构建部署

```groovy
pipeline {
    agent any

    environment {
        NODE_VERSION = '18'
        DEPLOY_PATH = '/var/www/html'
    }

    tools {
        nodejs "NodeJS-${NODE_VERSION}"
    }

    stages {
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
                branch 'main'
            }
            steps {
                sshagent(credentials: ['deploy-server-key']) {
                    sh "scp -r dist/* user@server:${DEPLOY_PATH}"
                }
            }
        }
    }
}
```

> 💡 **心得**：用 `npm ci` 而不是 `npm install`。`npm ci` 严格按照 `package-lock.json` 安装，构建结果更稳定可复现。

### 场景二：Docker 镜像构建与推送

```groovy
pipeline {
    agent any

    environment {
        REGISTRY = 'registry.example.com'
        IMAGE_NAME = "${REGISTRY}/my-app"
        DOCKER_CREDS = credentials('docker-registry')
    }

    stages {
        stage('Build Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
                sh "docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest"
            }
        }
        stage('Push Image') {
            steps {
                sh "echo ${DOCKER_CREDS_PSW} | docker login ${REGISTRY} -u ${DOCKER_CREDS_USR} --password-stdin"
                sh "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
                sh "docker push ${IMAGE_NAME}:latest"
            }
        }
        stage('Deploy to K8s') {
            when {
                branch 'main'
            }
            steps {
                sh "kubectl set image deployment/my-app my-app=${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }
    post {
        always {
            sh 'docker logout ${REGISTRY} || true'
            sh 'docker rmi ${IMAGE_NAME}:${BUILD_NUMBER} || true'
        }
    }
}
```

> 💡 **心得**：`post.always` 里一定要清理镜像和登出，不然磁盘很快就会被占满。`|| true` 是防止清理失败导致整个 post 报错。

### 场景三：Java Maven 项目

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
}
```

> 💡 **心得**：`tools` 里配置的 Maven 和 JDK 名称必须和 Jenkins 全局工具配置里的名称一致，不然会报错找不到工具。这是新手最容易忽略的地方。

---

## 踩坑记录

这里记录我学习过程中遇到的真实问题，省得你重复踩坑。

### 坑1：Jenkins 启动后页面打不开

**现象**：Docker 容器在运行，但浏览器访问 8080 端口没反应。

**原因**：Jenkins 首次启动需要初始化插件，可能需要 2-3 分钟。

**解决**：看日志 `docker logs -f jenkins`，等到出现 `Jenkins is fully up and running` 再访问。

### 坑2：Pipeline 报 `program file could not be found`

**现象**：执行 `sh 'npm install'` 时报错。

**原因**：Jenkins Agent 上没装 Node.js，或者没在 Jenkins 全局工具里配置。

**解决**：安装 NodeJS 插件，在全局工具配置中添加 NodeJS，然后在 Pipeline 里用 `tools { nodejs 'NodeJS-18' }`。

### 坑3：Git Clone 超时或失败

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

### 坑4：构建成功但部署失败，找不到构建产物

**现象**：Build 阶段编译出了文件，Deploy 阶段找不到。

**原因**：每个 `sh` 命令的工作目录可能不同，或者 `cleanWs()` 提前执行了。

**解决**：用 `dir('具体路径')` 明确指定工作目录，不要在中间步骤调用 `cleanWs()`。

### 坑5：Windows 上 sh 命令执行不了

**现象**：在 Windows 的 Jenkins 上，Pipeline 里的 `sh` 命令报错。

**原因**：Windows 没有 bash，`sh` 命令需要 Git Bash 或 WSL。

**解决**：Windows 上用 `bat` 代替 `sh`，或者安装 Git for Windows 后在 Jenkins 配置里指定 shell 路径。

```groovy
// Windows 用 bat
bat 'npm install'

// Linux/Mac 用 sh
sh 'npm install'
```

### 坑6：Credentials 在脚本式 Pipeline 中取不到值

**现象**：用 `credentials()` 取密码，输出是 `****`。

**原因**：这不是 bug，是 Jenkins 的安全机制，自动脱敏。

**解决**：不要尝试 echo 密码来调试，直接在需要的地方使用 `${CREDS_PSW}` 即可。

---

## 最佳实践

### 安全管理

- ✅ 使用 **Credentials** 存储敏感信息，绝不硬编码
- ✅ 启用 **Role-Based Strategy** 插件做权限控制
- ✅ 定期更新 Jenkins 和插件版本
- ✅ 启用 HTTPS，避免明文传输

### Pipeline 设计

- ✅ 始终使用 **声明式 Pipeline**，维护性更好
- ✅ 将 Jenkinsfile 纳入版本控制（Pipeline as Code）
- ✅ 使用 **Shared Libraries** 复用公共逻辑
- ✅ 合理使用 `parallel` 加速构建
- ✅ 设置 `timeout` 防止任务挂起

### 性能优化

- ✅ 使用 **增量构建**，只构建变更部分
- ✅ 配置 **Master/Agent** 分离，避免 Master 过载
- ✅ 使用 `cleanWs()` 清理工作空间
- ✅ 设置 `buildDiscarder` 限制构建历史保留数量
- ✅ 利用 **缓存**（如 Maven `.m2`、npm `node_modules`）

### 通知与反馈

```groovy
post {
    success {
        slackSend(channel: '#ci', color: 'good',
                  message: "✅ ${env.JOB_NAME} #${env.BUILD_NUMBER} succeeded")
    }
    failure {
        slackSend(channel: '#ci', color: 'danger',
                  message: "❌ ${env.JOB_NAME} #${env.BUILD_NUMBER} failed")
    }
}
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
高级 → 安全加固 → 性能调优 → 自定义插件 → GitOps 实践
```

### 推荐插件

| 插件 | 用途 | 是否必装 |
|------|------|----------|
| Git | Git 仓库集成 | ✅ 必装 |
| GitHub Integration | GitHub Webhook 触发 | ✅ 必装 |
| Pipeline | 流水线核心支持 | ✅ 必装 |
| Credentials Binding | 凭据管理 | ✅ 必装 |
| Docker | Docker 构建与部署 | 按需 |
| Kubernetes | K8s 集群部署 | 按需 |
| Blue Ocean | 现代化 Pipeline 可视化 | 推荐装 |
| Email Extension | 邮件通知 | 按需 |
| Slack | Slack 通知 | 按需 |
| SonarQube | 代码质量检查 | 按需 |

---

## License

MIT
