pipeline {
  agent any
  environment {
    IMAGE = "msai9182/demo-app"
    TAG   = "${BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Test') {
      steps {
        sh '''
          python3 -m venv venv
          . venv/bin/activate
          pip install -r requirements.txt
          pytest
        '''
      }
    }
    stage('Build') {
      steps { sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest .' }
    }
    stage('Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
            usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo $DH_PASS | docker login -u $DH_USER --password-stdin
            docker push $IMAGE:$TAG
            docker push $IMAGE:latest
          '''
        }
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker rm -f demo-app || true
          docker run -d --name demo-app -p 5000:5000 $IMAGE:$TAG
        '''
      }
    }
    stage('Smoke Test') {
      steps {
        sh '''
          sleep 5
          curl -f http://host.docker.internal:5000/health
        '''
      }
    }
  }
}