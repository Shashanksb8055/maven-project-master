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
        echo  "hello, $NAME! ${params.lastname}"
      }

      
    }
    stage('Test'){
      parallel{
        stage('testA'){
            steps{echo "Running test A..."}
        }
        stage('testB'){
            steps{echo "Running test B..."}
        }
      }
        post {
          success {
            archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
        }
      }

    }
    stage('deploy'){
      steps{
        echo "Deploying the application..."
      }
    }
  }
}