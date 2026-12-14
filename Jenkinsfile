
pipeline {

    agent any

    tools {
        jdk 'JDK21'
        maven 'mvn'
    }

    stages {

        // 1. Download Java project from GitHub
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Compile Java application
        stage('Code Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        // 3. Run Java unit tests
        stage('Run Tests') {
            steps {
                bat 'mvn test'
            }
        }

        // 4. SonarQube code analysis
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {

                    bat '''
                    mvn sonar:sonar ^
                    -Dsonar.projectKey=java-project ^
                    -Dsonar.projectName=JavaProject
                    '''

                }
            }
        }

    }

    post {

        success {
            echo 'Java Build and SonarQube Analysis Completed Successfully!'
        }

        failure {
            echo 'Pipeline Failed! Check Console Output.'
        }

        always {
            echo 'Jenkins Pipeline Execution Completed.'
        }

    }
}
