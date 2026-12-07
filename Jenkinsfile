
pipeline {
    agent any

    environment {
<<<<<<< HEAD
        AWS_REGION       = 'ap-southeast-3'
        AWS_ACCOUNT_ID   = '043105573013'
        ECR_REPOSITORY   = 'jenkins-demo'

        ECR_REGISTRY = '043105573013.dkr.ecr.ap-southeast-3.amazonaws.com'

        IMAGE_NAME = 'jenkins-demo'

        K8S_NAMESPACE = 'dev'
        HELM_RELEASE  = 'myapp'
=======
        // AWS Configuration
        AWS_REGION = 'ap-southeast-3'
        AWS_ACCOUNT_ID = '043105573013'

        // ECR Configuration
        ECR_REPOSITORY = 'jenkins-demo'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

        // Kubernetes Configuration
        EKS_CLUSTER = 'GANTI_NAMA_CLUSTER'
        K8S_NAMESPACE = 'dev'
        HELM_RELEASE = 'myapp'

        // Docker Image
        IMAGE_NAME = "${ECR_REPOSITORY}"
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
    }

    stages {

<<<<<<< HEAD
        stage('Checkout GitHub') {
            steps {
                echo 'Getting source code from GitHub'
=======
        stage('Checkout Source Code') {
            steps {
                echo 'Checkout GitHub Repository'
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
<<<<<<< HEAD
                    echo "=== Docker ==="
                    docker --version

                    echo "=== AWS CLI ==="
                    aws --version

                    echo "=== kubectl ==="
                    kubectl version --client

                    echo "=== Helm ==="
=======
                    echo "Checking installed tools..."

                    docker --version
                    aws --version
                    kubectl version --client
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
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
<<<<<<< HEAD
                        -t ${IMAGE_NAME}:${IMAGE_TAG} .
=======
                    -t ${IMAGE_NAME}:${IMAGE_TAG} .
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
                '''
            }
        }

        stage('Docker Test') {
            steps {
                sh '''
                    docker image inspect \
<<<<<<< HEAD
                        ${IMAGE_NAME}:${IMAGE_TAG}
=======
                    ${IMAGE_NAME}:${IMAGE_TAG}
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6

                    echo "Docker image build successful"
                '''
            }
        }

<<<<<<< HEAD
        stage('Login AWS ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                        --region ${AWS_REGION} \
                    | docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}
=======
        stage('Login to AWS ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                    --region ${AWS_REGION} \
                    | docker login \
                    --username AWS \
                    --password-stdin ${ECR_REGISTRY}
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker tag \
<<<<<<< HEAD
                        ${IMAGE_NAME}:${IMAGE_TAG} \
                        ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    docker push \
                        ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
=======
                    ${IMAGE_NAME}:${IMAGE_TAG} \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    docker push \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
                '''
            }
        }

<<<<<<< HEAD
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
=======
        stage('Configure EKS') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                    --region ${AWS_REGION} \
                    --name ${EKS_CLUSTER}
                '''
            }
        }

        stage('Check Kubernetes') {
            steps {
                sh '''
                    kubectl get deployments \
                    -n ${K8S_NAMESPACE}
                '''
            }
        }

        stage('Helm Validation') {
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
            steps {
                sh '''
                    helm lint ./helm/myapp
                '''
            }
        }

<<<<<<< HEAD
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
=======
        stage('Deploy to Kubernetes') {
            steps {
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
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
            }
        }

        stage('Verify Deployment') {
            steps {
<<<<<<< HEAD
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
=======
                sh '''
                    kubectl rollout status \
                    deployment/${HELM_RELEASE} \
                    -n ${K8S_NAMESPACE}

                    kubectl get pods \
                    -n ${K8S_NAMESPACE}

                    kubectl get services \
                    -n ${K8S_NAMESPACE}
                '''
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
            }
        }
    }

    post {
        success {
<<<<<<< HEAD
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
=======
            echo 'SUCCESS: Application deployed to Kubernetes!'
        }

        failure {
            echo 'FAILED: Please check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
  
>>>>>>> e4df41fa7168ad92819c243db17a9adf3defc2a6
