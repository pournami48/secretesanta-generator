
pipeline {

    agent any

    tools {
        jdk 'jdk'
        maven 'mvn'
    }

    stages {

        // 1. Git Checkout
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Build
        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }
    }

    // 3. Email Notification
    post {

        success {
            emailext(
                to: 'pournaminambiar2004@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    Hello,

                    Jenkins Build Completed Successfully!

                    Job Name: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Status: SUCCESS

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

                    Jenkins Build Failed!

                    Job Name: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Status: FAILURE

                    Console Output:
                    ${env.BUILD_URL}

                    Regards,
                    Jenkins CI/CD
                """
            )
        }
    }
}
