pipeline {

    agent any

    environment {

        IMAGE_NAME = "jenkins-pet"

    }

    stages {

        stage('Checkout') {

            steps {

                checkout scm

            }

        }

        stage('Build Image') {

            steps {

                sh '''

                docker build -t ${IMAGE_NAME}:latest .

                '''

            }

        }

        stage('Run Container') {

            steps {

                sh '''

                docker run -d --name petclinic-test -p 8085:80 ${IMAGE_NAME}:latest || true

                '''

            }

        }

        stage('Docker Compose') {

            steps {

                sh '''

                docker-compose down || true

                docker-compose up -d

                '''

            }

        }

        stage('Verify') {

            steps {

                sh '''

                docker ps

                docker images

                '''

            }

        }

    }

    post {

        success {

            echo "Pipeline Finished Successfully"

        }

        failure {

            echo "Pipeline Failed"

        }

    }

}