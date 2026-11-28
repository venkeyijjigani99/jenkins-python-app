pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/venkeyijjigani99/jenkins-python-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-python-app:v1 .'
            }
        }

        stage('Test Docker Image') {
            steps {
                sh 'docker images'
            }
        }
    }
}
