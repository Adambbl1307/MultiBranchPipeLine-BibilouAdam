pipeline {
    agent {
        docker {
            image 'my-maven-git:latest'
        }
    }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir('maven') {
                    sh 'mvn -B -Dmaven.repo.local="$WORKSPACE/.m2/repository" clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('maven') {
                    sh 'mvn -B -Dmaven.repo.local="$WORKSPACE/.m2/repository" test'
                }
            }
        }

        stage('Run') {
            steps {
                dir('maven') {
                    sh 'mvn -B -Dmaven.repo.local="$WORKSPACE/.m2/repository" package -DskipTests'
                    sh 'java -jar target/maven-1.1.1-SNAPSHOT.jar'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}