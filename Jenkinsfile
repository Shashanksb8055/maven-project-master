pipeline{

  agent {
    label 'built-in'
 }
  
  environment{
    NAME = "Shashank"
  }

  parameters {
     choice choices:['dev','staging', 'prod'], description: 'Select the environment', name: 'environment'
  }


  stages{
    stage('Build'){
      steps{
        sh 'mvn clean package -DskipTests=true'
        echo  "hello, $NAME!"
      }

      
    }
    stage('Test'){
      parallel{
        stage('testA'){
            agent {label 'ubuntu-agent'}
            steps{
                echo "Running test A..."
                sh 'mvn test'
                }
        }
        stage('testB'){
            agent {label 'ubuntu-agent'}
            steps{
                echo "Running test B..."
                sh 'mvn test'
            }
        }
      }
        post {
          success {
            dir("webapp/target/") {
              stash name: "maven-build", includes: "*.war"
            }
        }
      }

    }
    stage('deploy'){
      when{
        expression{params.environment=='dev'}
        beforeAgent true
      }
        agent {
            label 'ubuntu-agent'
        }
        steps{
            dir("/var/www/html"){
                unstash name: "maven-build"
            }

            sh"""
            cd /var/www/html
            jar -xvf webapp.war
            """
        }
    
    }
  }
}