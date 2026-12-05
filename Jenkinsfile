pipeline {
agent any

stages {
stage('Checkout') {
steps {
checkout scm
}
}
stage('Build Docker Image') {
steps {
sh 'docker build -t dimension-site:latest .'
}
}
stage('Deploy Container') {
steps {
sh '''
docker rm -f massively-site || true
docker rm -f dimension-site || true
docker run -d --name dimension-site --restart unless-stopped -p 80:80 dimension-site:latest
'''
}
}
}
}
