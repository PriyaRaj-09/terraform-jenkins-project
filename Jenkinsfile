pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 60, unit: 'MINUTES')
    }
    
    triggers {
        githubPush()
    }
    
    environment {
        AWS_REGION = 'ap-south-1'
        TF_IN_AUTOMATION = 'true'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Init') {
            steps {
                withAWS(credentials: 'aws-creds', region: "${AWS_REGION}") {
                    sh 'terraform init -input=false -no-color'
                }
            }
        }

        stage('Format & Validate') {
            steps {
                sh 'terraform fmt -check -recursive -no-color || echo "WARNING: run terraform fmt to tidy formatting"'
                sh 'terraform validate -no-color'
            }
        }

        stage('Terraform Plan') {
            steps {
                withAWS(credentials: 'aws-creds', region: "${AWS_REGION}") {
                    sh 'terraform plan -input=false -no-color -out=tfplan'
                    sh 'terraform show -no-color tfplan > tfplan.txt'
                }
                archiveArtifacts artifacts: 'tfplan.txt', fingerprint: true
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: 'Review the plan above. Apply these changes to AWS?',
                          ok: 'Yes, Apply'
                }
            }
        }

        stage('Terraform Apply') {
            steps {
                withAWS(credentials: 'aws-creds', region: "${AWS_REGION}") {
                    sh 'terraform apply -input=false -no-color tfplan'
                }
            }
        }

        stage('Show Outputs') {
            steps {
                withAWS(credentials: 'aws-creds', region: "${AWS_REGION}") {
                    sh 'terraform output -no-color'
                }
            }
        }
    }

    post {
        success { echo '✅ Infrastructure deployed successfully!' }
        aborted { echo '⛔ Apply was not approved - nothing changed.' }
        failure { echo '❌ Pipeline failed - check the logs above.' }
        always  { sh 'rm -f tfplan' }
    }
}
