pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        FRONTEND_DIR = 'frontend/dearvoice'
        BACKEND_DIR = 'backend'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Frontend Lint') {
            steps {
                dir("${FRONTEND_DIR}") {
                    sh 'npm ci'
                    sh 'npm run lint'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                dir("${FRONTEND_DIR}") {
                    sh 'npm run build'
                }
            }
        }

        stage('Backend Check') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh 'python manage.py check'
                }
            }
        }

        stage('Backend Test') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh 'python manage.py test'
                }
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully.'
        }
        failure {
            echo 'CI Pipeline failed. Check the console output.'
        }
        always {
            echo 'Pipeline finished.'
        }
    }
}
