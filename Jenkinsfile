pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = 'mayankkumar8629'
        GITOPS_REPO = 'https://github.com/mayankkumar8629/three-tier-app-gitops.git'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout Application Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t ${DOCKERHUB_USERNAME}/three-tier-backend:${IMAGE_TAG} ./backend
                    docker build -t ${DOCKERHUB_USERNAME}/three-tier-frontend:${IMAGE_TAG} ./frontend
                '''
            }
        }

        stage('Push Docker Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKERHUB_USERNAME}/three-tier-backend:${IMAGE_TAG}
                        docker push ${DOCKERHUB_USERNAME}/three-tier-frontend:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        stage('Clone and Update GitOps Repository') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-creds',
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_TOKEN'
                    )
                ]) {
                    sh '''
                        rm -rf gitops-repo

                        git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/mayankkumar8629/three-tier-app-gitops.git gitops-repo

                        cd gitops-repo

                        sed -i "s|image: ${DOCKERHUB_USERNAME}/three-tier-backend:.*|image: ${DOCKERHUB_USERNAME}/three-tier-backend:${IMAGE_TAG}|" kubernetes/backend/deployment.yaml

                        sed -i "s|image: ${DOCKERHUB_USERNAME}/three-tier-frontend:.*|image: ${DOCKERHUB_USERNAME}/three-tier-frontend:${IMAGE_TAG}|" kubernetes/frontend/deployment.yaml

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@example.com"

                        git add .

                        if git diff --cached --quiet; then
                            echo "No changes to commit"
                        else
                            git commit -m "Update images to tag ${IMAGE_TAG}"
                            git push origin main
                        fi
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully. Argo CD will deploy the new version automatically.' 
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.' 
        }
    }
}
