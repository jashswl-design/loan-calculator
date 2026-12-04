pipeline {
    agent {
        label 'linux-agent'
    }

    environment {
        APP_NAME       = 'loan-calculator'
        DEPLOY_ENABLED = 'true'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                echo "Cloning ${APP_NAME} repository..."
                checkout scm
            }
        }

        stage('2. Parallel Quality & Test Checks') {
            failFast true

            parallel {
                stage('Syntax & File Validation') {
                    steps {
                        echo 'Validating JavaScript syntax and required files...'
                        sh '''
                            node --check calculator.js
                            test -f index.html && test -f style.css && test -f calculator.js
                        '''
                    }
                }

                stage('Automated Unit Tests') {
                    steps {
                        echo 'Running unit tests via Makefile...'
                        sh 'make test'
                    }
                }

                stage('Security & Hygiene Check') {
                    steps {
                        echo 'Scanning for hardcoded secrets...'
                        sh '''
                            if grep -rn "PRIVATE KEY" . --exclude-dir=.git --exclude=Jenkinsfile; then
                                echo "ERROR: Private key detected in repository!"
                                exit 1
                            fi
                            echo "Security scan passed."
                        '''
                    }
                }
            }
        }

        stage('3. Deploy to Production') {
            when {
                allOf {
                    expression { return env.GIT_BRANCH == 'origin/main' }
                    environment name: 'DEPLOY_ENABLED', value: 'true'
                }
            }
            steps {
                echo 'All parallel checks passed. Deploying to Nginx (EC2-3)...'
                sh 'make deploy'
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${APP_NAME} passed all parallel checks and deployed."
        }
        failure {
            echo "FAILURE: ${APP_NAME} failed verification. Production untouched."
        }
        always {
            echo 'Cleaning up workspace...'
            cleanWs()
        }
    }
}
