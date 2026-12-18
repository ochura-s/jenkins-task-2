def jobName = ''
def buildDir = ''

pipeline {
    agent any

    environment {
        APP_PORT = '9090'
    }

    stages {
        stage('Build') {
            steps {
                script {
                    jobName = env.JOB_NAME
                    buildDir = env.WORKSPACE
                }
                sh 'mvn -B package -DskipTests'
            }
        }
        stage('Integration Test') {
            parallel {
                stage('Running Application') {
                    agent any
                    options {
                        timeout(time: 60, unit: 'SECONDS')
                    }
                    steps {
                        script {
                            try {
                                dir("${buildDir}/target") {
                                    echo "Starting ${jobName} application"
                                    sh 'java -jar contact.war'
                                }
                            } catch (Throwable e) {
                                echo 'Application stopped after 60 seconds'
                                currentBuild.result = 'SUCCESS'
                            }
                        }
                    }
                }
                stage('Running Test') {
                    steps {
                        sleep(time: 30, unit: 'SECONDS')
                        sh 'mvn -B test -Dtest=RestIT'
                    }
                }
            }
        }
    }
}
