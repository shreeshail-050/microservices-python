pipeline {
    agent { label 'windows' }

    stages {

        stage('Check Python') {
            steps {
                bat 'python --version'
            }
        }

        stage('Run Backend Service') {
            steps {
                dir('backend') {
                    bat 'python app.py --version'
                }
            }
        }

        stage('Run Frontend Service') {
            steps {
                dir('frontend') {
                    bat 'python app.py --version'
                }
            }
        }

        stage('Archive Source Code') {
            steps {
                archiveArtifacts artifacts: '**/*.py'
            }
        }
    }
}
