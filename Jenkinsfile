pipeline {
    agent any

    parameters {
        string(name: 'SERVICE_NAME', defaultValue: 'adservice', description: 'Name of the microservice to build')
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Docker image tag')
    }

    stages {
        stage('Build & Tag Docker Image') {
            steps {
                // Uses your Docker Hub credentials - ensure 'docker-cred' is registered in Jenkins
                withDockerRegistry(credentialsId: 'docker-cred', url: 'https://index.docker.io/v1/') {
                    sh "docker build -t rohandindadevops/${env.SERVICE_NAME}:${env.IMAGE_TAG} ."
                    sh "docker tag rohandindadevops/${env.SERVICE_NAME}:${env.IMAGE_TAG} rohandindadevops/${env.SERVICE_NAME}:\$(date +%Y%m%d%H%M)"
                }
            }
        }
        
        stage('Push Docker Image') {
            steps {
                withDockerRegistry(credentialsId: 'docker-cred', url: 'https://index.docker.io/v1/') {
                    sh "docker push rohandindadevops/${env.SERVICE_NAME}:${env.IMAGE_TAG}"
                }
            }
        }
        
        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: 'LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURNVENDQWhtZ0F3SUJBZ0lRQWhzeS80aUV5K3hOVGt4ckJUWVBvVEFOQmdrcWhraUc5dzBCQVFzRkFEQW4KTVJBd0RnWURWUVFLRXdkQlYxTWdSVXRUTVJNd0VRWURWUVFERXdwcmRXSmxjbTVsZEdWek1CNFhEVEkyTVRJeApPREE1TkRFd01Gb1hEVE14TVRJeE56QTVOREV3TUZvd0p6RVFNQTRHQTFVRUNoTUhRVmRUSUVWTFV6RVRNQkVHCkExVUVBeE1LYTNWaVpYSnVaWFJsY3pDQ0FTSXdEUVlKS29aSWh2Y05BUUVCQlFBRGdnRVBBRENDQVFvQ2dnRUIKQUw1YmFTYVFQNDMxS25pNTRaZE8wNjJVeEc2VVFNbFhaZW8vbmpMdFU5TG1wZW03RDNaUXpRRmVmNnFuSkpEbgpUQ3UweGIwUmM1TThMSlZFYUZXYTBmNVZRUStNM21kd2Nma0Z1eEYvUHJSREUrMlp3S3BpTDk3TDVhSzJ2bEdICkc0bGs1cms0QzBMVWdTRmdsdVBieWlzUFlJdEovTFNFS0ljMnVxQXovNG1KNGJiTmF4bW5PRnZvVHVUeUwvc3YKVEE1TmlvcjRsT0F5ZEtqMlgyL2xBdlIxcm9rdUQ3cnpTUjUvZlJlNUN2azZBYk5DdGRoQ0U3MWMvK2oyWDhZZQpLTXlpY0lQdWR3WTJkZTJrN3RGM3dER0MyNVFSbFhXZnREek9jWDFUblh2a3lYcDBMRHRtVGlERjNaMUxxZGRTCkJUTXZOSkRDVEFlN1QxUzY4QWtSZzBFQ0F3RUFBYU5aTUZjd0RnWURWUjBQQVFIL0JBUURBZ0trTUE4R0ExVWQKRXdFQi93UUZNQU1CQWY4d0hRWURWUjBPQkJZRUZORTNkZUs3MEI0azJKV2pCemV0OWNmcU1YWUxNQlVHQTFVZApFUVFPTUF5Q0NtdDFZbVZ5Ym1WMFpYTXdEUVlKS29aSWh2Y05BUUVMQlFBRGdnRUJBQnlneTY3bTUxMFFQcW0yCjNuTWtjL09pS09rZkYxZjY5MXZnS01rTmpEV21xdjJ4cG00Q1JhcnlxY0d3UTArWTdQQnV3d0ROZUROVm1wNkgKRGlMRFNWTVR1RkZGRkxZL3dCODNza3h4VUtpbjZMdXRpNHA5bUlGZTlJZjgvNkRNTVRzaFJxbzRnNUVqVmtuMQpGTEJhZ1NSYTdjR0lVb2FPQWYvaCs1Mm9iajgzYkcwM1pFSFpkODVGZGVESXNZSUNxVmljakJqMGtPZ042WW9ZClFaQkYwWkNTcnBzSUdkeUdkSFZqZEhQSmtqaWZ5NG5KcnlpL0J0UEpiTHhSbFA3cGpLR1IyQVUva3Q1NkcvWisKTmtHMUxJRHk4ZzRmVG13ajFyT2dBWW8yMXlLUFd1SHJTZ0YwK1dYc2JuUFBwUWN2aXZMUW', clusterName: 'EKS-1', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'https://7174C203A37EC6FC3CB4C221A97CA0D2.gr7.ap-southeast-2.eks.amazonaws.com']]) {
                    sh "kubectl apply -f deployment-service.yml"
                 }
            }
        }
        
        stage('verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: 'LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURNVENDQWhtZ0F3SUJBZ0lRQWhzeS80aUV5K3hOVGt4ckJUWVBvVEFOQmdrcWhraUc5dzBCQVFzRkFEQW4KTVJBd0RnWURWUVFLRXdkQlYxTWdSVXRUTVJNd0VRWURWUVFERXdwcmRXSmxjbTVsZEdWek1CNFhEVEkyTVRJeApPREE1TkRFd01Gb1hEVE14TVRJeE56QTVOREV3TUZvd0p6RVFNQTRHQTFVRUNoTUhRVmRUSUVWTFV6RVRNQkVHCkExVUVBeE1LYTNWaVpYSnVaWFJsY3pDQ0FTSXdEUVlKS29aSWh2Y05BUUVCQlFBRGdnRVBBRENDQVFvQ2dnRUIKQUw1YmFTYVFQNDMxS25pNTRaZE8wNjJVeEc2VVFNbFhaZW8vbmpMdFU5TG1wZW03RDNaUXpRRmVmNnFuSkpEbgpUQ3UweGIwUmM1TThMSlZFYUZXYTBmNVZRUStNM21kd2Nma0Z1eEYvUHJSREUrMlp3S3BpTDk3TDVhSzJ2bEdICkc0bGs1cms0QzBMVWdTRmdsdVBieWlzUFlJdEovTFNFS0ljMnVxQXovNG1KNGJiTmF4bW5PRnZvVHVUeUwvc3YKVEE1TmlvcjRsT0F5ZEtqMlgyL2xBdlIxcm9rdUQ3cnpTUjUvZlJlNUN2azZBYk5DdGRoQ0U3MWMvK2oyWDhZZQpLTXlpY0lQdWR3WTJkZTJrN3RGM3dER0MyNVFSbFhXZnREek9jWDFUblh2a3lYcDBMRHRtVGlERjNaMUxxZGRTCkJUTXZOSkRDVEFlN1QxUzY4QWtSZzBFQ0F3RUFBYU5aTUZjd0RnWURWUjBQQVFIL0JBUURBZ0trTUE4R0ExVWQKRXdFQi93UUZNQU1CQWY4d0hRWURWUjBPQkJZRUZORTNkZUs3MEI0azJKV2pCemV0OWNmcU1YWUxNQlVHQTFVZApFUVFPTUF5Q0NtdDFZbVZ5Ym1WMFpYTXdEUVlKS29aSWh2Y05BUUVMQlFBRGdnRUJBQnlneTY3bTUxMFFQcW0yCjNuTWtjL09pS09rZkYxZjY5MXZnS01rTmpEV21xdjJ4cG00Q1JhcnlxY0d3UTArWTdQQnV3d0ROZUROVm1wNkgKRGlMRFNWTVR1RkZGRkxZL3dCODNza3h4VUtpbjZMdXRpNHA5bUlGZTlJZjgvNkRNTVRzaFJxbzRnNUVqVmtuMQpGTEJhZ1NSYTdjR0lVb2FPQWYvaCs1Mm9iajgzYkcwM1pFSFpkODVGZGVESXNZSUNxVmljakJqMGtPZ042WW9ZClFaQkYwWkNTcnBzSUdkeUdkSFZqZEhQSmtqaWZ5NG5KcnlpL0J0UEpiTHhSbFA3cGpLR1IyQVUva3Q1NkcvWisKTmtHMUxJRHk4ZzRmVG13ajFyT2dBWW8yMXlLUFd1SHJTZ0YwK1dYc2JuUFBwUWN2aXZMUW', clusterName: 'EKS-1', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'https://7174C203A37EC6FC3CB4C221A97CA0D2.gr7.ap-southeast-2.eks.amazonaws.com']]) {
                    sh "kubectl get svc -n webapps"
                }
            }
        }
    }
}