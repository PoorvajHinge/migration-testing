pipeline {
    agent any

    environment {
        APP_NAME = "DemoApp"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo "Cloning source code..."
                git 'https://github.com/git/git.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}..."
                sh 'mkdir -p build'
                sh 'echo "Build Successful" > build/output.txt'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'echo "All Tests Passed"'
            }
        }

        stage('Code Quality') {
            steps {
                echo "Checking code quality..."
                sh 'echo "SonarQube Scan Completed"'
            }
        }

        stage('Package') {
            steps {
                echo "Packaging application..."
                sh 'tar -czf demoapp.tar.gz build/'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                sh 'echo "Deployment Successful"'
            }
        }
    }

    post {

        always {
            echo "Pipeline execution completed."
        }

        success {
            echo "Pipeline executed successfully!"
        }

        failure {
            echo "Pipeline failed!"
        }
    }
}
