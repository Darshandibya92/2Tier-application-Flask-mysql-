pipeline{
    agent any
    
    stages{
        stage('Clone repo'){
            steps{
                sh 'git clone https://github.com/Darshandibya92/2Tier-application-Flask-mysql-.git'
            }
        }
        stage('Build image'){
            steps{
                sh 'docker build -t flask-app .'
            }
        }
        stage('Deploy with docker compose'){
            steps{
                // existing container if they are running
                sh 'docker compose down || true'
                // start app, rebuilding flask image
                sh 'docker compose up -d --build'
            }
        }
    }
}
