
pipeline {
    agent any    //runs on any available agent

    stages {  // this block contains all the stages of the pipeline

        stage('Checkout') { 
            steps {
                checkout scm
                echo 'Source code checked out successfully!'
            }
        }

        stage('Verify Project') {
            steps {
                sh 'pwd'
                sh 'ls -la'

                sh 'test -f docker-compose.yml'
                sh 'test -f client/Dockerfile'
                sh 'test -f server/Dockerfile'

                echo 'All Docker configuration files found!'
            }
        }

        stage('Docker Build') {
    steps {
        echo 'Building Backend Docker Image...'

        sh 'docker build -t ai-blog-backend-ci ./server'   //builds the backend Docker image using the Dockerfile in the server directory

        echo 'Building Frontend Docker Image...'

        sh 'docker build -t ai-blog-frontend-ci ./client'   //builds the frontend Docker image using the Dockerfile in the client directory

        echo 'Both Docker images built successfully!'
    }
}

    }
}
