pipeline {
    agent any

    environment {
        APP_PORT = '9090'
        JOB_TITLE = "${env.JOB_NAME}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B package'
            }
        }

        stage('Integration Test') {
            parallel {
                stage('Running Application') {
                    steps {
                        script {
                            try {
                                timeout(time: 60, unit: 'SECONDS') {
                                    dir('target') {
                                        sh 'java -jar contact.war'
                                    }
                                }
                            } catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e) {
                                if (e.isActualInterruption()) {
                                    throw e
                                }
                                echo 'Application stopped by timeout'
                            }
                        }
                    }
                }

                stage('Running Test') {
                    steps {
                        sleep time: 30, unit: 'SECONDS'
                        sh 'mvn -B -Dtest=RestIT test'
                    }
                }
            }
        }
    }
}
