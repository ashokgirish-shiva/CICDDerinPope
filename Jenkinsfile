pipeline {
  agent any
  stages {
   stage("SCM Checkout"){
              steps{
              git 'https://github.com/ashokgirish-shiva/CICDDerinPope.git'
              }
          }
    stage('Verify browsers are installed') {
      steps {
               bat 'firefox --version'
      }
    }
    stage('Run Tests') {
      steps {
        bat 'mvn clean test'
      }
    }
  }
}