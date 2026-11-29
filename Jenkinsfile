pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-devops-project:latest .'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml -f service.yaml'
                sh 'kubectl rollout restart deployment/my-app'
                sh 'kubectl get pods'
                sh 'kubectl get svc'
            }
        }
    }
}
