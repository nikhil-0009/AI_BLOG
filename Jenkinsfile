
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

    }
}
