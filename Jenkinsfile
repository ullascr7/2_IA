pipeline {
    agent any

    environment {
        DOCKER_CMD = '"C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"'
        DOCKERHUB_IMAGE = "ullas9011/my-java-app:latest"
        SONAR_PROJECT_KEY = "my-project"
    }

    stages {
        stage('Checkout from GitHub') {
            steps {
                git branch: 'main', url: 'https://github.com/ullascr7/2_IA.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat "${DOCKER_CMD} build -t ${DOCKERHUB_IMAGE} ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                bat "${DOCKER_CMD} login -u ullas9011 -p dckr_pat_vQpe32TezdXOEB8WpFHc8Nyuf94"
                bat "${DOCKER_CMD} push ${DOCKERHUB_IMAGE}"
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube-Local') {
                        bat "javac App.java"
                        bat "\"${scannerHome}\\bin\\sonar-scanner.bat\" -Dsonar.projectKey=${SONAR_PROJECT_KEY} -Dsonar.sources=. -Dsonar.java.binaries=."
                    }
                }
            }
        }
    }
}
