pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code fetched from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-app .'
            }
        }

        stage('Run Test Container') {
            steps {
                sh 'docker rm -f test-container || true'
                sh 'docker run -d --name test-container -p 3001:3000 devops-app'
            }
        }

        stage('Health Check') {
            steps {
                sh 'sleep 5'
                sh 'curl -f http://localhost:3001/health'
            }
        }
    }
}

