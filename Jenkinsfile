
pipeline {
    agent any

    environment {
        AWS_REGION     = 'ap-southeast-3'
        AWS_ACCOUNT_ID = '043105573013'
        ECR_REPOSITORY = 'jenkins-demo'

        ECR_REGISTRY = '043105573013.dkr.ecr.ap-southeast-3.amazonaws.com'

        IMAGE_NAME = 'jenkins-demo'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code from GitHub'
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
                    whoami
                    docker --version
                    aws --version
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
                '''
            }
        }

        stage('ECR Login') {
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

        stage('Push to ECR') {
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

        stage('Verify ECR Image') {
            steps {
                sh '''
                    aws ecr describe-images \
                      --repository-name ${ECR_REPOSITORY} \
                      --image-ids imageTag=${IMAGE_TAG} \
                      --region ${AWS_REGION}
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image uploaded to AWS ECR!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }
    }
}
