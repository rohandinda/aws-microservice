pipeline {
    agent any

    environment {
        K8_SERVER = 'https://7174C203A37EC6FC3CB4C221A97CA0D2.gr7.ap-southeast-2.eks.amazonaws.com'
        K8_CA = 'LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURNVENDQWhtZ0F3SUJBZ0lRQWhzeS80aUV5K3hOVGt4ckJUWVBvVEFOQmdrcWhraUc5dzBCQVFzRkFEQW4KTVJBd0RnWURWUVFLRXdkQlYxTWdSVXRUTVJNd0VRWURWUVFERXdwcmRXSmxjbTVsZEdWek1CNFhEVEkyTVRJeApPREE1TkRFd01Gb1hEVE14TVRJeE56QTVOREV3TUZvd0p6RVFNQTRHQTFVRUNoTUhRVmRUSUVWTFV6RVRNQkVHCkExVUVBeE1LYTNWaVpYSnVaWFJsY3pDQ0FTSXdEUVlKS29aSWh2Y05BUUVCQlFBRGdnRVBBRENDQVFvQ2dnRUIKQUw1YmFTYVFQNDMxS25pNTRaZE8wNjJVeEc2VVFNbFhaZW8vbmpMdFU5TG1wZW03RDNaUXpRRmVmNnFuSkpEbgpUQ3UweGIwUmM1TThMSlZFYUZXYTBmNVZRUStNM21kd2Nma0Z1eEYvUHJSREUrMlp3S3BpTDk3TDVhSzJ2bEdICkc0bGs1cms0QzBMVWdTRmdsdVBieWlzUFlJdEovTFNFS0ljMnVxQXovNG1KNGJiTmF4bW5PRnZvVHVUeUwvc3YKVEE1TmlvcjRsT0F5ZEtqMlgyL2xBdlIxcm9rdUQ3cnpTUjUvZlJlNUN2azZBYk5DdGRoQ0U3MWMvK2oyWDhZZQpLTXlpY0lQdWR3WTJkZTJrN3RGM3dER0MyNVFSbFhXZnREek9jWDFUblh2a3lYcDBMRHRtVGlERjNaMUxxZGRTCkJUTXZOSkRDVEFlN1QxUzY4QWtSZzBFQ0F3RUFBYU5aTUZjd0RnWURWUjBQQVFIL0JBUURBZ0trTUE4R0ExVWQKRXdFQi93UUZNQU1CQWY4d0hRWURWUjBPQkJZRUZORTNkZUs3MEI0azJKV2pCemV0OWNmcU1YWUxNQlVHQTFVZApFUVFPTUF5Q0NtdDFZbVZ5Ym1WMFpYTXdEUVlKS29aSWh2Y05BUUVMQlFBRGdnRUJBQnlneTY3bTUxMFFQcW0yCjNuTWtjL09pS09rZkYxZjY5MXZnS01rTmpEV21xdjJ4cG00Q1JhcnlxY0d3UTArWTdQQnV3d0ROZUROVm1wNkgKRGlMRFNWTVR1RkZGRkxZL3dCODNza3h4VUtpbjZMdXRpNHA5bUlGZTlJZjgvNkRNTVRzaFJxbzRnNUVqVmtuMQpGTEJhZ1NSYTdjR0lVb2FPQWYvaCs1Mm9iajgzYkcwM1pFSFpkODVGZGVESXNZSUNxVmljakJqMGtPZ042WW9ZClFaQkYwWkNTcnBzSUdkeUdkSFZqZEhQSmtqaWZ5NG5KcnlpL0J0UEpiTHhSbFA3cGpLR1IyQVUva3Q1NkcvWisKTmtHMUxJRHk4ZzRmVG13ajFyT2dBWW8yMXlLUFd1SHJTZ0YwK1dYc2JuUFBwUWN2aXZMUQ'
    }

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'k8-token', usernameVariable: 'K8_USER', passwordVariable: 'K8_PASS')]) {
                    sh '''
                        if [ -n "$K8_PASS" ]; then K8_TOKEN="$K8_PASS"; else K8_TOKEN="$K8_USER"; fi
                        test -n "$K8_TOKEN" || { echo "k8-token is empty"; exit 1; }
                        echo "$K8_CA" | base64 -d > ca.crt
                        kubectl --server="$K8_SERVER" --certificate-authority=ca.crt --token="$K8_TOKEN" apply -f deployment-service.yml
                    '''
                }
            }
        }

        stage('verify Deployment') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'k8-token', usernameVariable: 'K8_USER', passwordVariable: 'K8_PASS')]) {
                    sh '''
                        if [ -n "$K8_PASS" ]; then K8_TOKEN="$K8_PASS"; else K8_TOKEN="$K8_USER"; fi
                        echo "$K8_CA" | base64 -d > ca.crt
                        kubectl --server="$K8_SERVER" --certificate-authority=ca.crt --token="$K8_TOKEN" get svc -n webapps
                    '''
                }
            }
        }
    }
}
