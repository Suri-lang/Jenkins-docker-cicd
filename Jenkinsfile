pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting application code from GitHub'
                checkout scm
            }
        }

        stage('Verify Docker') {
            steps {
                bat '"C:/Users/kinja/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"C:/Users/kinja/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t my-devops-app:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                bat '''
                "C:/Users/kinja/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" rm -f my-devops-container 2>NUL
                "C:/Users/kinja/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" run -d --name my-devops-container -p 8081:80 my-devops-app:latest
                '''
            }
        }

        stage('Test Application') {
            steps {
                bat 'curl.exe -f http://localhost:8081'
            }
        }
    }
}