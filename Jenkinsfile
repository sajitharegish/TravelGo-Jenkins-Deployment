pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Backend Dependencies') {
            steps {
                dir('server') {
                    sh 'npm ci --omit=dev'
                }
            }
        }

        stage('Build Completed') {
            steps {
                echo 'TravelGo dependencies installed successfully!'
            }
        }
    }
}
