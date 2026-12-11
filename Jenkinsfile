@Library('JenkinsTesLib@main') _

pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:7.8.0'
                    reuseNode true
                }
            }
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            agent {
                docker {
                    image 'node:7.8.0'
                    reuseNode true
                }
            }
            steps {
                sh 'npm test'
            }
        }

        stage('Lint Dockerfile') {
            steps {
                sh 'docker run --rm -i hadolint/hadolint < Dockerfile'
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
                        env.DOCKER_IMAGE = 'jouk2310/nodemain:v1.0'
                    } else {
                        env.DOCKER_IMAGE = 'jouk2310/nodedev:v1.0'
                    }

                    sh 'docker build -t "$DOCKER_IMAGE" .'
                }
            }
        }

        stage('Scan Docker Image for Vulnerabilities') {
            when {
                anyOf {
                    branch 'main'
                    branch 'dev'
                }
            }
            steps {
                sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --exit-code 0 --severity HIGH,MEDIUM,LOW --no-progress "$DOCKER_IMAGE"'
            }
        }

        stage('Docker push') {
            when {
                anyOf {
                    branch 'main'
                    branch 'dev'
                }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-credentials',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) 
                {
                    sh '''
                        printf '%s' "$DOCKERHUB_TOKEN" | docker login --username "$DOCKERHUB_USER" --password-stdin
                        docker push "$DOCKER_IMAGE"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to main') {
            when {
                branch 'main'
            }
            steps {
                build job: 'Deploy_to_main', wait: true, propagate: true
                DeployToMain(anyparam: 'main')
            }
        }

        stage('Deploy to dev') {
            when {
                branch 'dev'
            }
            steps {
                build job: 'Deploy_to_dev', wait: true, propagate: true
            }
        }
    }
}
