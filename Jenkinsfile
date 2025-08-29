
pipeline {
    agent any

    environment {
        PROJECT = "qwiklabs-gcp-04-9183d430e63d"
        APP_NAME = "gceme"
        FE_SVC_NAME = "${APP_NAME}-frontend"
        CLUSTER = "jenkins-cd"
        CLUSTER_ZONE = "us-west1-b"
        IMAGE_TAG = "gcr.io/${PROJECT}/${APP_NAME}:${env.BRANCH_NAME}.${env.BUILD_NUMBER}"
        JENKINS_CRED = "${PROJECT}"
    }

    stages {
        stage('Build') {
            steps {
                container('golang') {
                    sh 'go build -v ./...'
                }
            }
        }

        stage('Test') {
            steps {
                container('golang') {
                    sh 'go test ./...'
                }
            }
        }

        stage('Docker Build & Push') {
            steps {
                sh """
                    docker build -t $IMAGE_TAG .
                    docker push $IMAGE_TAG
                """
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh """
                    gcloud container clusters get-credentials $CLUSTER --zone $CLUSTER_ZONE --project $PROJECT
                    kubectl apply -f k8s/${env.BRANCH_NAME} -n ${env.BRANCH_NAME}
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline finished successfully!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
