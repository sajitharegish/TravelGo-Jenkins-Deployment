
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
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

