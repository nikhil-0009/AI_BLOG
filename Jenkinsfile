
pipeline {
    agent any

    stages {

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

                sh 'docker build -t ai-blog-backend-ci:latest ./server'

                echo 'Building Frontend Docker Image...'

                sh 'docker build -t ai-blog-frontend-ci:latest ./client'

                echo 'Both Docker images built successfully!'
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    file(credentialsId: 'ai-blog-env', variable: 'BACKEND_ENV_FILE')
                ]) {
                    echo 'Deploying AI Blog application...'

                    sh '''
                        docker compose -p ai_blog_websitemajor-project up -d

                        echo "Deployment status:"
                        docker compose -p ai_blog_websitemajor-project ps
                    '''
                }
            }
        }
    }
}
