pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t hybrid-web:latest .'
            }
        }
        stage('Test Build') {
            steps {
                sh 'grep -q "Hybrid Cloud" index.html'
            }
        }
        stage('Deploy Container') {
            steps {
                sh '''
                    docker stop private-web || true
                    docker rm private-web || true
                    docker run -d --name private-web --restart unless-stopped -p 5000:80 hybrid-web:latest
                '''
            }
        }
    }
}