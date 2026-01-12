pipeline {
    agent any

    environment {
        PATH = "/var/jenkins_home/bin:${env.PATH}"
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([string(credentialsId: 'groq-api-key', variable: 'GROQ_API_KEY')]) {
                    sh '''
                        set -e

                        echo "Creating .env file..."
                        echo "GROQ_API_KEY=${GROQ_API_KEY}" > .env

                        echo "Preparing folders..."
                        mkdir -p cv_chroma_db results data temp_uploads

                        echo "Restarting containers..."
                        docker-compose down || true
                        docker-compose build --no-cache
                        docker-compose up -d

                        echo "Deployment complete!"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'rm -f .env || true'
        }

        success {
            echo "Pipeline succeeded!"
        }

        failure {
            echo "Pipeline failed!"
        }
    }
}