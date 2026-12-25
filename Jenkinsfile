
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'rahulacharya06/quickcart'
        IMAGE_TAG = "ec2-${BUILD_NUMBER}"
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                checkout scm
                echo 'Code checkout successful!'
            }
        }

        stage('Check Files') {
            steps {
                sh 'ls -la'
                sh 'ls index.html style.css dockerfile Jenkinsfile'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -f dockerfile \
                    -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Pull Docker Image') {
            steps {
                sh '''
                    docker pull $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Deploy on Same EC2') {
            steps {
                sh '''
                    docker rm -f quickcart-container || true

                    docker run -d \
                        --name quickcart-container \
                        --restart unless-stopped \
                        -p 80:80 \
                        $IMAGE_NAME:$IMAGE_TAG

                    docker ps
                '''
            }
        }
    }

    post {
        success {
            echo 'QuickCart CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
