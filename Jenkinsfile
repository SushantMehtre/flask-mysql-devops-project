pipeline {

    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    environment {
        IMAGE_NAME = 'sushant018/flask-todo'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout DevOps Repository') {
            steps {
                checkout scm
            }
        }

        stage('Checkout Application Source') {
            steps {
                dir('source') {
                    git branch: 'main',
                        url: 'https://github.com/shim369/Flask-MySQL-Todo-App.git'
                }
            }
        }

        stage('Prepare Build Files') {
            steps {
                sh '''
                    cp Dockerfile source/
                    cp requirements.txt source/
                    cp .dockerignore source/
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t $IMAGE_NAME:$IMAGE_TAG source/
                '''
            }
        }

        stage('Test Docker Image') {
            steps {
                sh '''
                    docker run --rm \
                    --entrypoint python \
                    $IMAGE_NAME:$IMAGE_TAG \
                    -c "from app import create_app; print('Application import successful')"
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG

                        docker tag $IMAGE_NAME:$IMAGE_TAG \
                        $IMAGE_NAME:latest

                        docker push $IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Verify Existing Deployment') {
            steps {
                sh '''
                    docker ps
                    curl -f http://localhost:5173
                '''
            }
        }
    }

    post {

        success {
            echo 'CI pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
