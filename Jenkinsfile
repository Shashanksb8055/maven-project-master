
pipeline {

    agent {
        label 'built-in'
    }

    environment {
        NAME = "Shashank"
    }

    parameters {
        choice choices: ['dev', 'staging', 'prod'],
               description: 'Select the environment',
               name: 'environment'
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests=true'
                echo "hello, $NAME!"
            }
        }

        stage('Test') {
            parallel {

                stage('testA') {
                    agent {
                        label 'ubuntu-agent'
                    }
                    steps {
                        echo "Running test A..."
                        sh 'mvn test'
                    }
                }

                stage('testB') {
                    agent {
                        label 'ubuntu-agent'
                    }
                    steps {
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

        stage('deploy dev') {
            when {
                expression { params.environment == 'dev' }
                beforeAgent true
            }

            agent {
                label 'ubuntu-agent'
            }

            steps {
                dir("/var/www/html/dev") {
                    unstash name: "maven-build"
                }

                sh '''
                    cd /var/www/html/dev
                    jar -xvf webapp.war
                '''
            }
        }

        stage('deploy staging') {
            when {
                expression { params.environment == 'staging' }
                beforeAgent true
            }

            agent {
                label 'built-in'
            }

            steps {
                timeout(time: 5, unit: 'DAYS') {
                    input message: "Deploy to staging?",
                          ok: "Yes, deploy!"
                }

                dir("/var/www/html/staging") {
                    unstash name: "maven-build"
                }

                sh '''
                    cd /var/www/html/staging
                    jar -xvf webapp.war
                '''
            }
        }

        stage('deploy prod') {
            when {
                expression { params.environment == 'prod' }
                beforeAgent true
            }

            agent {
                label 'ubuntu-agent'
            }

            steps {
                dir("/var/www/html/prod") {
                    unstash name: "maven-build"
                }

                sh '''
                    cd /var/www/html/prod
                    jar -xvf webapp.war
                '''
            }
        }
    }
}
