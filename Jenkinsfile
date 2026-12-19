pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY'), string(credentialsId: 'aws-session-token', variable: 'AWS_SESSION_TOKEN')]) {
                    sh '''
                        if [ -z "$AWS_SESSION_TOKEN" ]; then unset AWS_SESSION_TOKEN; fi
                        aws eks update-kubeconfig --name EKS-1 --region ap-southeast-2
                        kubectl apply -f deployment-service.yml
                    '''
                }
            }
        }

        stage('verify Deployment') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY'), string(credentialsId: 'aws-session-token', variable: 'AWS_SESSION_TOKEN')]) {
                    sh '''
                        if [ -z "$AWS_SESSION_TOKEN" ]; then unset AWS_SESSION_TOKEN; fi
                        aws eks update-kubeconfig --name EKS-1 --region ap-southeast-2
                        kubectl get svc -n webapps
                    '''
                }
            }
        }
    }
}
