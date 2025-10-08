pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Running PowerShell build script...'
                powershell './build.ps1'
            }
        }

        stage('Archive Results') {
            steps {
                echo 'Archiving build artifacts...'
                archiveArtifacts artifacts: '*.log', fingerprint: true, allowEmptyArchive: true
            }
        }
    }

    post {
        success {
            echo "Pipeline finished successfully at ${new Date()}"
        }
        failure {
            echo "Pipeline failed at ${new Date()}"
        }
    }
}
