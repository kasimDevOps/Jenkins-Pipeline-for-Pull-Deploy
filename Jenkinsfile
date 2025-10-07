pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "kasimrock64/python-flask-app"  // Docker Hub repo
        DOCKER_TAG = "latest"                          // Image tag
        DEPLOY_PORT = "5000"                           // Port to expose
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds') // Jenkins Docker Hub credentials
    }

    stages {
        stage('Login to Docker Hub') {
            steps {
                echo "🔑 Logging into Docker Hub..."
                sh "echo ${DOCKERHUB_CREDENTIALS_PSW} | docker login -u ${DOCKERHUB_CREDENTIALS_USR} --password-stdin"
            }
        }

        stage('Pull Docker Image') {
            steps {
                echo "📥 Pulling Docker image from Docker Hub..."
                sh "docker pull ${DOCKER_IMAGE}:${DOCKER_TAG}"
            }
        }

        stage('Stop Existing Container') {
            steps {
                echo "🛑 Stopping any existing container..."
                sh """
                    if [ \$(docker ps -q -f name=python-flask-app) ]; then
                        docker stop python-flask-app
                        docker rm python-flask-app
                    else
                        echo 'No existing container running.'
                    fi
                """
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "🚀 Running Docker container..."
                sh """
                    docker run -d --name python-flask-app -p ${DEPLOY_PORT}:5000 ${DOCKER_IMAGE}:${DOCKER_TAG}
                """
            }
        }
    }

    post {
        success {
            echo "✅ Application deployed successfully at port ${DEPLOY_PORT}!"
        }
        failure {
            echo "❌ Deployment failed. Check Jenkins logs."
        }
    }
}
