pipeline {
    agent any

    environment {
        IMAGE = "your-ecr-repo-url"
    }

    stages {
        stage('Clone Code') {
            steps {
                git 'https://github.com/your-username/devops-ci-cd-pipeline-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-app .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag my-app:latest $IMAGE'
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin $IMAGE
                docker push $IMAGE
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }
}