
pipeline {
    agent any

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t image1 .'
            }
        }

        stage('Tag') {
            steps {
                sh 'docker tag image1 kruthikreddy25/paytm:${IMAGE_TAG}'
            }
        }

        stage('Push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh 'docker push kruthikreddy25/paytm:${IMAGE_TAG}'
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f bank-app || true
                    docker run -d --name bank-app -p 1111:80 kruthikreddy25/paytm:${IMAGE_TAG}
                '''
            }
        }
    }
}
