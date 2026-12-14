pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'node -v && npm -v'
                sh 'npm install'
            }
        }

        stage('Automated Test') {
            steps {
                sh 'node --check server.js'
                sh '''
                    PORT=3099 node server.js &
                    SERVER_PID=$!
                    trap "kill $SERVER_PID 2>/dev/null || true" EXIT
                    sleep 2
                    curl -sf http://localhost:3099/ | grep -q "BMI"
                    curl -sf http://localhost:3099/chart | grep -q "html"
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh 'npm audit --audit-level=high || true'
                sh 'grep -rnE "(password|secret|api_key)\\s*=" --include="*.js" . || echo "No hardcoded secrets found"'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline executed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed. Review the console output.'
        }
    }
}