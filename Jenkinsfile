pipeline {
    agent any

    tools {
        nodejs 'nodejs'
    }

    environment {
        FRONT_DIR = 'frontend'
        BACK_DIR = 'backend'
        DOCKERHUB = credentials('dockerhub')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/<ton_username>/my-fullstack-app.git'
            }
        }

        stage('Install Dependencies') {
            parallel {
                stage('Frontend') {
                    steps {
                        dir("${FRONT_DIR}") {
                            sh 'npm install'
                        }
                    }
                }
                stage('Backend') {
                    steps {
                        dir("${BACK_DIR}") {
                            sh 'npm install'
                        }
                    }
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir("${FRONT_DIR}") {
                    sh 'npm run build'
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    sh """
                    docker build -t ${DOCKERHUB_USR}/frontend:latest ${FRONT_DIR}
                    docker build -t ${DOCKERHUB_USR}/backend:latest ${BACK_DIR}
                    """
                }
            }
        }

        stage('Push Docker Images') {
            steps {
                script {
                    sh """
                    echo ${DOCKERHUB_PSW} | docker login -u ${DOCKERHUB_USR} --password-stdin
                    docker push ${DOCKERHUB_USR}/frontend:latest
                    docker push ${DOCKERHUB_USR}/backend:latest
                    """
                }
            }
        }
    }

    post {
        success {
            echo "✅ Build completé avec succès"
        }
        failure {
            echo "❌ Erreur dans le pipeline"
        }
    }
}
