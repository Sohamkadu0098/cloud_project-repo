pipeline {
    agent any

    parameters {
        choice(
            name: 'DEPLOY_TARGET',
            choices: ['BOTH', 'PRIVATE', 'PUBLIC'],
            description: 'Select PRIVATE (Kali Docker), PUBLIC (AWS EC2), or BOTH'
        )
    }

    stages {
        stage('Deploy Private Cloud (Kali Docker)') {
            when {
                expression { params.DEPLOY_TARGET == 'PRIVATE' || params.DEPLOY_TARGET == 'BOTH' }
            }
            steps {
                sh '''
                    docker build -t hybrid-web:latest .
                    docker stop private-web || true
                    docker rm private-web || true
                    docker run -d --name private-web --restart unless-stopped -p 127.0.0.1:5000:80 hybrid-web:latest
                    sleep 2
                    curl -sf http://127.0.0.1:5000 | grep -q "Private Cloud"
                '''
            }
        }

        stage('Deploy Public Cloud (AWS EC2)') {
            when {
                expression { params.DEPLOY_TARGET == 'PUBLIC' || params.DEPLOY_TARGET == 'BOTH' }
            }
            steps {
                sh '''
                    scp -o StrictHostKeyChecking=no public/index.html ubuntu@16.178.134.11:/var/www/html/index.html
                    curl -sf http://16.178.134.11 | grep -q "Public Cloud"
                '''
            }
        }
    }
}