pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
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

        stage('Prepare') {
            steps {
                script {
                    env.SHORT_COMMIT = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.SHORT_COMMIT}"
                }

                echo "Build: ${env.IMAGE_TAG}"
            }
        }

        stage('Test Frontend') {
            steps {
                script {
                    docker.image('node:26').inside {
                        dir("${FRONTEND_DIR}") {
                            sh 'npm ci'
                            sh 'npm run lint'
                        }
                    }
                }
            }
        }

        stage('Build Frontend') {
            steps {
                script {
                    docker.image('node:26').inside {
                        dir("${FRONTEND_DIR}") {
                            sh 'npm ci'
                            sh 'npm run build'
                        }
                    }
                }
            }
        }

        stage('Build Backend Image') {
            steps {
                script {
                    docker.build(
                        "dearvoice-backend:${IMAGE_TAG}",
                        "./backend"
                    )
                }
            }
        }

        stage('Test Backend') {
            steps {
                script {
                    docker.image("dearvoice-backend:${IMAGE_TAG}").inside {
                        dir("${BACKEND_DIR}") {
                            sh 'python manage.py check'
                            sh 'python manage.py test'
                        }
                    }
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
