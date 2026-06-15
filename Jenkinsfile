pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                url: 'https://github.com/aayushi262004/devops5.git'
            }
        }

        stage('Check Maven Version') {
            steps {
                sh 'mvn -version'
            }
        }

        stage('Clean Project') {
            steps {
                sh 'mvn clean'
            }
        }

        stage('Build WAR File') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Deploy using Ansible') {
            steps {
                sh 'ansible-playbook -i ansible/hosts ansible/deploy.yml --connection=local'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -s http://localhost:9090/maven-webapp/ | head -10'
            }
        }

        stage('Deployment Success') {
            steps {
                echo 'Web Application deployed successfully on Tomcat via Ansible!'
            }
        }
    }

    post {

        success {
            echo 'Pipeline Executed Successfully'
        }

        failure {
            echo 'Pipeline Failed'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
