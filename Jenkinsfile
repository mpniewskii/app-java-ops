pipeline {
    agent any

    tools {
        jdk 'Java 21'
    }

    environment {
        JAVA_HOME = tool 'Java'
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/mpniewskii/app-java.git', branch: 'main'
            }
        }

        stage('Compile') {
            steps {
                bat '''
                    if not exist build\\classes mkdir build\\classes
                    javac -d build\\classes Main.java
                '''
            }
        }

        stage('Prepare Manifest') {
            steps {
                bat '''
                    echo Main-Class: Main> build\\classes\\MANIFEST.MF
                    echo.>> build\\classes\\MANIFEST.MF
                '''
            }
        }

        stage('Package') {
            steps {
                bat '''
                    if not exist build\\jar mkdir build\\jar
                    jar cfm build\\jar\\MyApplication.jar build\\classes\\MANIFEST.MF -C build\\classes .
                '''
            }
        }

        stage('Run') {
            steps {
                bat 'java -jar build\\jar\\MyApplication.jar'
            }
        }
    }
}
