pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Getting application code from Github'
                checkout scm


            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t my-devops-app:latest .'
                
            }
        }

           }
        }

        stage('Deploy Application') {
            steps {
                bat '''docker rm -f my-devops-container 2>NUL
                docker run -d --name my-devops-container -p 8081:80 my-devops-app:latest'''
                
            }
        }
         }
        }

        stage('Test Application') {
            steps {
                bat 'curl.exe -f http://localhost:8081
                
            }
        }
    }
}


