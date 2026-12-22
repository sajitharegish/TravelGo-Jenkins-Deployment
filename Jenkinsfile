
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Installing frontend and backend dependencies...'

                dir('server') {
                    sh 'npm ci --omit=dev'
                }
            }
        }

        stage('Deploy TravelGo') {
            steps {
                sh 'sudo /usr/local/bin/deploy-travelgo'
            }
        }
    }

    post {
        success {
            echo 'TravelGo deployment successful!'
        }

        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}

