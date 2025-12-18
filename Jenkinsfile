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
        sh 'docker build -t hello-express:latest .'
      }
    }

    stage('Run Container') {
      steps {
        sh '''
          docker rm -f hello-express || true
          docker run -d -p 3000:3000 --name hello-express hello-express:latest
        '''
      }
    }
  }
}
