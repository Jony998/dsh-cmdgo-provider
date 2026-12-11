pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                echo "仓库已拉取，当前目录内容："
                sh 'ls -la'
            }
        }

        stage('Environment') {
            steps {
                sh 'echo "--- 系统信息 ---"'
                sh 'uname -a'
                sh 'echo "--- Node 环境（M1 阶段会正式安装）---"'
                sh 'node --version || echo "Node 尚未安装，跳过"'
                sh 'npm --version || echo "npm 尚未安装，跳过"'
            }
        }
    }

    post {
        always {
            echo "构建结束，结果：${currentBuild.currentResult}"
        }
    }
}
