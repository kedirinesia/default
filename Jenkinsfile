pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    jenkins: "slave"
spec:
  containers:
  - name: golang
    image: golang:1.21
    command:
    - cat
    tty: true
    volumeMounts:
    - name: workspace-volume
      mountPath: /home/jenkins/agent
  - name: gcloud
    image: gcr.io/cloud-builders/gcloud
    command:
    - cat
    tty: true
    volumeMounts:
    - name: workspace-volume
      mountPath: /home/jenkins/agent
  - name: kubectl
    image: gcr.io/cloud-builders/kubectl
    command:
    - cat
    tty: true
    volumeMounts:
    - name: workspace-volume
      mountPath: /home/jenkins/agent
  - name: jnlp
    image: jenkins/inbound-agent:latest
    env:
    - name: JENKINS_SECRET
      value: "********"
    - name: JENKINS_AGENT_NAME
      value: "sample-app-agent"
    volumeMounts:
    - name: workspace-volume
      mountPath: /home/jenkins/agent
  volumes:
  - name: workspace-volume
    emptyDir: {}
"""
        }
    }

    environment {
        GO111MODULE = "on"   // aktifkan Go Modules
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            container('golang') {
                steps {
                    sh '''
                    cd $WORKSPACE
                    go mod tidy
                    go mod download
                    go test ./...
                    '''
                }
            }
        }

        stage('Build and push image') {
            steps {
                container('gcloud') {
                    sh '''
                    echo "Build and push Docker image here"
                    '''
                }
            }
        }

        stage('Deploy Canary') {
            steps {
                container('kubectl') {
                    sh '''
                    echo "Deploy canary here"
                    '''
                }
            }
        }
    }
}
