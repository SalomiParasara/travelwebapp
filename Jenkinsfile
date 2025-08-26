pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/SalomiParasara/travelwebapp.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                // Build Docker image using nginx for static site
                sh 'docker build -t travel-picker:latest -f Dockerfile .'
            }
        }

        stage('Run Docker Container') {
            steps {
                // Stop and remove old container if exists
                sh 'docker rm -f travel-picker || true'

                // Run new container on port 8081
                sh 'docker run -d -p 8081:80 --name travel-picker travel-picker:latest'
            }
        }
    }

    post {
        always {
            echo "✅ Pipeline completed. Visit http://localhost:8081 to see Travel Picker."
        }
    }
}
