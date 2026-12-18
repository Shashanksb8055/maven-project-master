pipeline{

  agent {
  label 'ubuntu-agent'
  }

  stages{
    stage('Build'){
      steps{
        sh 'mvn clean package'
      }

      post {
      success {
        archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
      }
      }
    }
    stage('Test'){
      steps{
        echo "Running tests..."
      }
    }
    stage('deploy'){
      steps{
        echo "Deploying the application..."
      }
    }
  }
}