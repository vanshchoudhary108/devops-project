pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/vanshchoudhary108/devops-project.git'
            }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t devops-nginx .'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                docker rm -f devops-nginx || true
                docker run -d -p 8080:80 --name devops-nginx --restart unless-stopped devops-nginx
                '''
            }
        }
    }
}
