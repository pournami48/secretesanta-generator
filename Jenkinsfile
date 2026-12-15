
pipeline {

    agent any

    tools {
        jdk 'jdk'
        maven 'mvn'
    }

    environment {
        DOCKER_USER = 'unni2004'
        IMAGE_NAME = 'java-project'
    }

    stages {

        // 1. Git Checkout
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Code Build
        stage('Code Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        // 3. Run Tests
        stage('Run Tests') {
            steps {
                bat 'mvn test'
            }
        }

        // 4. Build Package
        stage('Build Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }

        // 5. SonarQube Analysis
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=java-project'
                }
            }
        }

        // 6. Docker Build and Push
        stage('Docker Build and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    bat '''
                        docker build -t %DOCKER_USER%/%IMAGE_NAME%:latest .

                        echo %DOCKER_PASSWORD% | docker login -u %DOCKER_USERNAME% --password-stdin

                        docker push %DOCKER_USER%/%IMAGE_NAME%:latest

                        docker logout
                    '''
                }
            }
        }
    }

    // 7. Email Notification
    post {

        success {
            emailext(
                to: 'pournaminambiar2004@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    Hello,

                    Your Jenkins Pipeline Completed Successfully!

                    Job Name: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Status: SUCCESS

                    Docker Image:
                    ${env.DOCKER_USER}/${env.IMAGE_NAME}:latest

                    Build URL:
                    ${env.BUILD_URL}

                    Regards,
                    Jenkins CI/CD
                """
            )
        }

        failure {
            emailext(
                to: 'pournaminambiar2004@gmail.com',
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    Hello,

                    Your Jenkins Pipeline Failed!

                    Job Name: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Status: FAILURE

                    Please check Jenkins Console Output:

                    ${env.BUILD_URL}

                    Regards,
                    Jenkins CI/CD
                """
            )
        }
    }
}
