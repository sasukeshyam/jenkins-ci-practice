pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "shyampandit04/my-app"
        DOCKER_CREDS = credentials('dockerhub-creds')
        IMAGE_TAG = "${env.BRANCH_NAME.replaceAll('/', '-')}-${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} ."
            }
        }

        stage('Push to DockerHub') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    echo "$DOCKER_CREDS_PSW" | docker login -u "$DOCKER_CREDS_USR" --password-stdin
                    docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy to Minikube') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    kubectl apply -f k8s-deploy.yaml
                    kubectl set image deployment/my-app my-app=${DOCKER_IMAGE}:${IMAGE_TAG}
                    kubectl rollout status deployment/my-app
                '''
            }
        }
    }

    post {
        always {
            sh "docker rmi ${DOCKER_IMAGE}:${IMAGE_TAG} || true"
            cleanWs()
        }
    }
}