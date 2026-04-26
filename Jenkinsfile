pipeline {
    agent any

    environment {
        DOCKER_REGISTRY  = 'your-registry.example.com'          // replace with your registry
        IMAGE_NAME       = "${DOCKER_REGISTRY}/todos-backend"
        IMAGE_TAG        = "${GIT_COMMIT[0..7]}"
        K8S_NAMESPACE    = 'todos'
        KUBECONFIG_CRED  = 'k8s-kubeconfig'                     // Jenkins credential ID
        REGISTRY_CRED    = 'docker-registry-credentials'        // Jenkins credential ID
    }

    options {
        timeout(time: 20, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Building branch: ${env.BRANCH_NAME} @ ${IMAGE_TAG}"
            }
        }

        stage('Install & Test') {
            agent {
                docker {
                    image 'node:20-alpine'
                    reuseNode true
                }
            }
            steps {
                dir('backend') {
                    sh 'npm ci'
                    // sh 'npm test'   // uncomment when tests are added
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${REGISTRY_CRED}",
                    usernameVariable: 'REGISTRY_USER',
                    passwordVariable: 'REGISTRY_PASS'
                )]) {
                    sh '''
                        echo "$REGISTRY_PASS" | docker login ${DOCKER_REGISTRY} -u "$REGISTRY_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            when {
                anyOf {
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                withCredentials([file(credentialsId: "${KUBECONFIG_CRED}", variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl create namespace ${K8S_NAMESPACE} --dry-run=client -o yaml | kubectl apply -f -

                        # Apply secret and service
                        kubectl apply -f k8s/secret.yaml
                        kubectl apply -f k8s/service.yaml

                        # Inject the built image tag into the deployment manifest and apply
                        sed "s|DOCKER_REGISTRY/todos-backend:IMAGE_TAG|${IMAGE_NAME}:${IMAGE_TAG}|g" \
                            k8s/deployment.yaml | kubectl apply -f -

                        # Wait for rollout to complete
                        kubectl rollout status deployment/todos-backend -n ${K8S_NAMESPACE} --timeout=120s
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Deployed ${IMAGE_NAME}:${IMAGE_TAG} to namespace '${K8S_NAMESPACE}' successfully."
        }
        failure {
            echo "Pipeline failed. Check logs above."
        }
        always {
            sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest || true"
        }
    }
}
