pipeline {
    agent any
    environment {
        IMAGE_NAME = 'docker-ci-cd-project'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:latest .'
            }
        }
        stage('Test') {
            steps {
                sh 'docker run --rm ${IMAGE_NAME}:latest python -c "from app import app; print(\"app import successful\")"'
            }
        }
        stage('Publish') {
            when {
                expression { env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'master' }
            }
            steps {
                echo 'Publish stage can be added here with registry credentials.'
            }
        }
    }
}
