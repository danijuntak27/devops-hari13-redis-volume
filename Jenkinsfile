pipeline {
    agent any

    stages {
        stage ('Build Images'){
            steps {
                sh 'docker compose build'
            }
        }
        stage ('Up Services'){
            steps {
                sh 'docker compose up -d'
            }
        }
        stage ('Test Endpoint'){
            steps {
                
            }
        }
    }


}