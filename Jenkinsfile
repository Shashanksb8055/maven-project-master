pipeline{

  agent {
  label 'ubuntu-agent'
  }
  
  environment{
    NAME = "Shashank"
  }

  parameters {
  string defaultValue: 'SB', name: 'lastname'
  }


  stages{
    stage('Build'){
      steps{
        sh 'mvn clean package'
        echo $NAME "hello, $NAME! ${params.lastname}"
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