
pipeline {
    agent any

    environment {
        AWS_REGION       = 'ap-southeast-3'
        AWS_ACCOUNT_ID   = '043105573013'
        ECR_REPOSITORY   = 'jenkins-demo'

        ECR_REGISTRY = '043105573013.dkr.ecr.ap-southeast-3.amazonaws.com'

        IMAGE_NAME = 'jenkins-demo'

        K8S_NAMESPACE = 'dev'
        HELM_RELEASE  = 'myapp'
    }

    stages {

        stage('Checkout GitHub') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
                    echo "=== Docker ==="
                    docker --version

                    echo "=== AWS CLI ==="
                    aws --version

                    echo "=== kubectl ==="
                    kubectl version --client

                    echo "=== Helm ==="
                    helm version
                '''
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    env.IMAGE_TAG = "${BUILD_NUMBER}"
                }

                sh '''
                    docker build \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Docker Test') {
            steps {
                sh '''
                    docker image inspect \
                        ${IMAGE_NAME}:${IMAGE_TAG}

                    echo "Docker image build successful"
                '''
            }
        }

        stage('Login AWS ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                        --region ${AWS_REGION} \
                    | docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker tag \
                        ${IMAGE_NAME}:${IMAGE_TAG} \
                        ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    docker push \
                        ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

        stage('Prepare ECR Pull Secret') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig-k8s',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        set +x

                        ECR_PASSWORD=$(aws ecr get-login-password \
                            --region ${AWS_REGION})

                        kubectl create secret docker-registry ecr-registry-secret \
                            --namespace=${K8S_NAMESPACE} \
                            --docker-server=${ECR_REGISTRY} \
                            --docker-username=AWS \
                            --docker-password="${ECR_PASSWORD}" \
                            --dry-run=client -o yaml | kubectl apply -f -

                        unset ECR_PASSWORD
                    '''
                }
            }
        }

        stage('Helm Lint') {
            steps {
                sh '''
                    helm lint ./helm/myapp
                '''
            }
        }

        stage('Deploy with Helm') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig-k8s',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        helm upgrade --install ${HELM_RELEASE} \
                            ./helm/myapp \
                            --namespace ${K8S_NAMESPACE} \
                            --set image.repository=${ECR_REGISTRY}/${ECR_REPOSITORY} \
                            --set image.tag=${IMAGE_TAG} \
                            --wait \
                            --atomic \
                            --timeout 5m
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig-k8s',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        kubectl rollout status \
                            deployment/${HELM_RELEASE} \
                            -n ${K8S_NAMESPACE}

                        kubectl get pods \
                            -n ${K8S_NAMESPACE}

                        kubectl get services \
                            -n ${K8S_NAMESPACE}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Image pushed to ECR and deployed to Kubernetes!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline completed.'
        }
    }
}
