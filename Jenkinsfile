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
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat "echo %DOCKER_PASS% | ${DOCKER_CMD} login -u %DOCKER_USER% --password-stdin"
                    bat "${DOCKER_CMD} push ${DOCKERHUB_IMAGE}"
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat "sonar-scanner -Dsonar.projectKey=${SONAR_PROJECT_KEY} -Dsonar.sources=."
                }
            }
        }
    }
}
