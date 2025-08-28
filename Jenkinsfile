pipeline {
    agent {
        docker {image 'node:18-alpine'}
    }

    stages {
        stage('Install Dependencies') {
            steps {
                echo 'Installing Node.js dependencies (there aren\'t any)...'
            }
        }
        stage('Run Tests') {
            steps {
                echo 'Running application tests...'
                sh 'node index.test.js'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'All tests passed. Build successful.'
        }
        failure {
            echo 'Tests failed. Build failed.'
        }
    }
}