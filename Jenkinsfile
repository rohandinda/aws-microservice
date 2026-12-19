pipeline {
    agent any

    environment {
        EKS_SERVER = 'https://7174C203A37EC6FC3CB4C221A97CA0D2.gr7.ap-southeast-2.eks.amazonaws.com'
        EKS_CLUSTER = 'EKS-1'
        NAMESPACE = 'webapps'
    }

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'k8-token', usernameVariable: 'K8_USER', passwordVariable: 'K8_TOKEN')]) {
                    sh '''
                        set -e
                        case "$K8_TOKEN" in
                            eyJ*) TOKEN="$K8_TOKEN" ;;
                            *) case "$K8_USER" in eyJ*) TOKEN="$K8_USER" ;; *) TOKEN="$K8_TOKEN" ;; esac ;;
                        esac
                        kubectl config set-cluster "$EKS_CLUSTER" --server="$EKS_SERVER" --insecure-skip-tls-verify=true
                        kubectl config set-credentials jenkins --token="$TOKEN"
                        kubectl config set-context jenkins --cluster="$EKS_CLUSTER" --user=jenkins --namespace="$NAMESPACE"
                        kubectl config use-context jenkins

                        kubectl apply -n "$NAMESPACE" -f deployment-service.yml
                        kubectl rollout status deployment/frontend -n "$NAMESPACE" --timeout=300s || true
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'k8-token', usernameVariable: 'K8_USER', passwordVariable: 'K8_TOKEN')]) {
                    sh '''
                        set -e
                        case "$K8_TOKEN" in
                            eyJ*) TOKEN="$K8_TOKEN" ;;
                            *) case "$K8_USER" in eyJ*) TOKEN="$K8_USER" ;; *) TOKEN="$K8_TOKEN" ;; esac ;;
                        esac
                        kubectl config set-cluster "$EKS_CLUSTER" --server="$EKS_SERVER" --insecure-skip-tls-verify=true
                        kubectl config set-credentials jenkins --token="$TOKEN"
                        kubectl config set-context jenkins --cluster="$EKS_CLUSTER" --user=jenkins --namespace="$NAMESPACE"
                        kubectl config use-context jenkins

                        echo "=== Pods ==="
                        kubectl get pods -n "$NAMESPACE" -o wide

                        echo "=== Services ==="
                        kubectl get svc -n "$NAMESPACE"

                        echo "=== Live App Link ==="
                        HOST=""
                        for i in $(seq 1 30); do
                            HOST=$(kubectl get svc frontend-external -n "$NAMESPACE" -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true)
                            if [ -z "$HOST" ]; then
                                HOST=$(kubectl get svc frontend-external -n "$NAMESPACE" -o jsonpath='{.status.loadBalancer.ingress[0].ip}' 2>/dev/null || true)
                            fi
                            if [ -n "$HOST" ]; then
                                break
                            fi
                            echo "Waiting for LoadBalancer external address... ($i/30)"
                            sleep 10
                        done

                        if [ -n "$HOST" ]; then
                            echo "App URL: http://$HOST"
                        else
                            echo "LoadBalancer address not assigned yet. Check: kubectl get svc frontend-external -n $NAMESPACE"
                            exit 1
                        fi
                    '''
                }
            }
        }
    }
}