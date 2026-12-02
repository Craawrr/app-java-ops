pipeline {
    agent any

    tools {
        jdk 'Java 25'
    }

    environment {
        JAVA_HOME = "${tool 'Java 25'}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/TWOJ-LOGIN/TWOJE-REPO-Z-MAIN.git'
            }
        }

        stage('Compile') {
            steps {
                bat '''
                    if not exist "build\\classes" mkdir "build\\classes"
                    "%JAVA_HOME%\\bin\\javac.exe" -d build\\classes src\\Main.java
                '''
            }
        }

        stage('Prepare Manifest') {
            steps {
                bat '''
                    if not exist "build\\classes" mkdir "build\\classes"
                    >"build\\classes\\manifest.mf" echo Main-Class: Main
                '''
            }
        }

        stage('Package') {
            steps {
                bat '''
                    if not exist "build\\jar" mkdir "build\\jar"
                    "%JAVA_HOME%\\bin\\jar.exe" cfm build\\jar\\MyApplication.jar build\\classes\\manifest.mf -C build\\classes .
                '''
            }
        }

        stage('Run') {
            steps {
                bat '''
                    "%JAVA_HOME%\\bin\\java.exe" -jar build\\jar\\MyApplication.jar
                '''
            }
        }
    }
}
