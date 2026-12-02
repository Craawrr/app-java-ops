pipeline {
    agent any

    tools {
        // JDK skonfigurowane w Jenkinsie pod nazwą "Java 25"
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
                sh '''
                    mkdir -p build/classes
                    "${JAVA_HOME}/bin/javac" -d build/classes src/Main.java
                '''
            }
        }

        stage('Prepare Manifest') {
            steps {
                sh '''
                    mkdir -p build/classes
                    printf "Main-Class: Main\\n" > build/classes/manifest.mf
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                    mkdir -p build/jar
                    "${JAVA_HOME}/bin/jar" cfm build/jar/MyApplication.jar build/classes/manifest.mf -C build/classes .
                '''
            }
        }

        stage('Run') {
            steps {
                sh '''
                    "${JAVA_HOME}/bin/java" -jar build/jar/MyApplication.jar
                '''
            }
        }
    }
}
