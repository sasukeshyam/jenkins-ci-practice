pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout stage'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'echo Build process started'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'echo Tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment stage'
                sh 'echo Deployment completed'
            }
        }
    }
}
