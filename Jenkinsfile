
pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Verify JAR') {
            steps {
                sh 'ls -lh target/*.jar'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t springboot-demo:1.0 .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Checking Docker image...'
                sh 'docker images springboot-demo'
            }
        }
		
		stage('Deploy') {
			steps {
				echo 'Deploying Spring Boot application...'

				sh '''
					docker rm -f springboot-app || true

					docker run -d \
						--name springboot-app \
						-p 8081:8080 \
						springboot-demo:1.0
				'''
			}
		}
		stage('Verify Deployment') {
			steps {
				sh '''
					sleep 10
					curl -f http://docker:8081/hello
				'''
			}
		}

    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
