pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_U', passwordVariable: 'AWS_P')]) {
                    sh '''
                        set -e
                        export AWS_ACCESS_KEY_ID="$AWS_U"
                        export AWS_SECRET_ACCESS_KEY="$AWS_P"
                        if ! aws sts get-caller-identity >/dev/null 2>&1; then
                            export AWS_ACCESS_KEY_ID="$AWS_P"
                            export AWS_SECRET_ACCESS_KEY="$AWS_U"
                        fi
                        aws sts get-caller-identity --output text
                        aws eks update-kubeconfig --name EKS-1 --region ap-southeast-2
                        kubectl apply -f deployment-service.yml
                    '''
                }
            }
        }

        stage('verify Deployment') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_U', passwordVariable: 'AWS_P')]) {
                    sh '''
                        set -e
                        export AWS_ACCESS_KEY_ID="$AWS_U"
                        export AWS_SECRET_ACCESS_KEY="$AWS_P"
                        if ! aws sts get-caller-identity >/dev/null 2>&1; then
                            export AWS_ACCESS_KEY_ID="$AWS_P"
                            export AWS_SECRET_ACCESS_KEY="$AWS_U"
                        fi
                        aws eks update-kubeconfig --name EKS-1 --region ap-southeast-2
                        kubectl get svc -n webapps
                    '''
                }
            }
        }
    }
}
