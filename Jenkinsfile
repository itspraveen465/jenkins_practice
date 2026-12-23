pipeline {
  agent { 
    node { 
        label 'ROBOSHOP' 
    } 
  }
  stages {
    stage('Build') {
      steps {
        sh 'echo "Building..."'
      }
    }
    stage('Test') {
      steps {
        sh 'echo "Testing..."'
      }
    }
  }
  post {
    failure {
      echo 'Pipeline failed.'
    }
  }
}