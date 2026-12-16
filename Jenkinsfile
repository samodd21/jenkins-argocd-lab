pipeline {
    agent {
        label 'linux'
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }

    environment {
        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/jenkins-argocd-lab'
        TEST_PORT = '8082'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run -d \
                    --name argocd-test-${BUILD_NUMBER} \
                    -p 127.0.0.1:${TEST_PORT}:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}

                    curl --fail \
                    --retry 10 \
                    --retry-all-errors \
                    --retry-delay 2 \
                    http://127.0.0.1:${TEST_PORT}
                '''
            }
            post {
                always {
                    sh '''
                        docker rm -f \
                        argocd-test-${BUILD_NUMBER} || true
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | \
                        docker login -u "$DOCKER_USER" \
                        --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Update Kubernetes Manifest') {
            steps {
                sh '''
                    sed -i "s|image: .*|image: ${IMAGE_NAME}:${BUILD_NUMBER}|" \
                    k8s/deployment.yaml

                    cat k8s/deployment.yaml
                '''
            }
        }

        stage('Push Changes to GitHub') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'github-credentials',
                        gitToolName: 'Default'
                    )
                ]) {
                    sh '''
                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"

                        git add k8s/deployment.yaml

                        git commit -m "Update image to ${BUILD_NUMBER}"

                        git push origin HEAD:main
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed.'
        }
    }
}
