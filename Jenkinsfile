pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Pull code from GitHub
                git branch: 'main', url: 'https://github.com/SalomiParasara/travelwebapp.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                // Build Docker image for Travel Picker
                sh 'docker build -t travel-picker:latest .'
            }
        }

        stage('Run Docker Container') {
            steps {
                // Stop & remove old container if exists
                sh 'docker rm -f travel-picker || true'

                // Run container on port 8081
                sh 'docker run -d -p 8081:80 --name travel-picker travel-picker:latest'
            }
        }
    }

    post {
        always {
            echo "✅ Pipeline completed. Your Travel Picker app is available at http://localhost:8081"
        }
    }
}
