pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                sh '''
                    aws eks update-kubeconfig --name EKS-1 --region ap-southeast-2
                    kubectl apply -f deployment-service.yml
                '''
            }
        }

        stage('verify Deployment') {
            steps {
                sh '''
                    aws eks update-kubeconfig --name EKS-1 --region ap-southeast-2
                    kubectl get svc -n webapps
                '''
            }
        }
    }
}
