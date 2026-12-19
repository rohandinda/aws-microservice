pipeline {
    agent any

    stages {
        stage('Deployed to Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'EKS-1', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'https://7174C203A37EC6FC3CB4C221A97CA0D2.gr7.ap-southeast-2.eks.amazonaws.com']]) {
                sh "kubectl apply -f deployment-service.yml"
                sleep 60
                    
                    
                }
            }
        }
        
        stage('verify deplyoment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'EKS-1', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'https://7174C203A37EC6FC3CB4C221A97CA0D2.gr7.ap-southeast-2.eks.amazonaws.com']]) {
                    sh "kubectl get all -n webapps"
}
            }
        }
    }
}
