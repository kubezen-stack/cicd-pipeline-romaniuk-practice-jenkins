pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }
    stages {
        stage('Build') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Docker build') {
            when {
                anyOf {
                    branch 'main'
                    branch 'dev'
                }
            }
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.DOCKER_IMAGE = 'nodemain:v1.0'
                        env.CONTAINER_NAME = 'nodemain'
                        env.HOST_PORT = '3000'
                    } else {
                        env.DOCKER_IMAGE = 'nodedev:v1.0'
                        env.CONTAINER_NAME = 'nodedev'
                        env.HOST_PORT = '3001'
                    }

                    sh 'docker build -t "$DOCKER_IMAGE" .'
                }
            }
        }

        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    branch 'dev'
                }
            }
            steps {
                sh '''
                    if docker ps -a --format '{{.Names}}' | grep -Fxq "$CONTAINER_NAME"; then
                        docker rm -f "$CONTAINER_NAME"
                    fi
                    docker run -d --name "$CONTAINER_NAME" -p "$HOST_PORT:3000" "$DOCKER_IMAGE"
                '''
            }
        }
    }
}
