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
                sh '''
                sleep 5
                curl -f http://localhost:5000 || exit 1
                '''
            }
        }
        stage ('Check Redis Data'){
            steps {
                sh 'docker exec redis_service redis-cli GET counter || trus'
            }
        }
        stage('Show Running Containers'){
            steps{
                sh 'docker ps'
            }
        }
    }


}