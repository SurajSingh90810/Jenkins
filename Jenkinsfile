pipeline {
    agent any
tools {
        nodejs 'node20'
    }
    environment {
        VERCEL_TOKEN = credentials('vercel_token')
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                sh 'CI=true npm test'
            }
        }
        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
        stage('Deploy') {
            steps {
                sh 'npx vercel --prod --token $VERCEL_TOKEN --yes'
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}