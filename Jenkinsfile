
pipeline {
    agent any

    environment {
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
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Checkout GitHub Repository'
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
                    echo "Checking installed tools..."

                    docker --version
                    aws --version
                    kubectl version --client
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

        stage('Login to AWS ECR') {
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
            steps {
                sh '''
                    helm lint ./helm/myapp
                '''
            }
        }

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
            }
        }

        stage('Verify Deployment') {
            steps {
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

    post {
        success {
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
  
