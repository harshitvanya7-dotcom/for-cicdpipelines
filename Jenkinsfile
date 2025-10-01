pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-username/my-data-pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t my-data-pipeline:latest .'
                }
            }
        }

        stage('Run Pipeline in Docker') {
            steps {
                script {
                    sh 'docker run --rm my-data-pipeline:latest'
                }
            }
        }

        stage('Push to DockerHub (Optional)') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKER_TOKEN')]) {
                    sh 'echo $DOCKER_TOKEN | docker login -u your-dockerhub-username --password-stdin'
                    sh 'docker tag my-data-pipeline:latest your-dockerhub-username/my-data-pipeline:latest'
                    sh 'docker push your-dockerhub-username/my-data-pipeline:latest'
                }
            }
        }
    }
}
