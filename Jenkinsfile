pipeline{
  agent any
  stages{
    stage('checkout'){
      steps{
        checkout scm
      }
    }
    stage('build'){
      steps{
        echo "verifying python application"
        bat 'python -m py_compile app.py'
      }
    }
    stage('test'){
      steps{
        echo "excuted automated tests"
        bat 'python unittest app'
      }
    }
    stage('run'){
      steps{
        bat 'python app.py'
      }
    }
  }
  post{
    success{
      echo "CI-Pipeline success"
    }
    failure{
      echo "Failed"
    }
  }
}
