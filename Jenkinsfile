pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // 从Git仓库拉取代码，如果Jenkins任务已配置，此步可省略
                git branch: 'main', url: 'https://github.com/your-username/your-repo.git'[reference:23]
            }
        }
        stage('Run Postman Tests') {
            steps {
                sh '''
                    # 安装newman (如果Jenkins全局没装，可以在这里装)
                    # npm install -g newman[reference:24]

                    # 运行Postman测试集合
                    newman run ReqRes实战.json -e ReqRes-Dev.json --reporters cli,junit --reporter-junit-export report.xml[reference:25]
                '''
            }
        }
        stage('Publish Results') {
            steps {
                // 发布JUnit格式的测试报告
                junit 'report.xml'[reference:26]
            }
        }
    }
}