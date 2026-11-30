@Library('sharedlibrary')_

pipeline {
    environment {
        ecrRegistry = "070797855002.dkr.ecr.ap-south-1.amazonaws.com"
        imageName = "${ecrRegistry}/frontend"
        branchName = sh(script: 'echo $BRANCH_NAME | sed "s#/#-#"', returnStdout: true).trim()
        gitCommit = "${GIT_COMMIT[0..6]}"
        dockerTag = "${branchName}-${gitCommit}-${env.BUILD_NUMBER}"
        gitRepoURL = "https://github.com/artisantek/project-movie-analyzer-frontend.git"
    }
    agent {
        label 'agent'
    }
    parameters {
        booleanParam(
            name: 'DEPLOY_TO_PROD',
            defaultValue: false,
            description: 'Manual trigger only: enable to deploy master to PROD inactive Blue-Green slot'
        )
    }
    stages {
        stage('Git Checkout') {
            steps {
                gitCheckout("$gitRepoURL", "$BRANCH_NAME", "githubCred")
            }
        }

        stage('Docker Build') {
            steps {
                dockerImageBuild('$imageName', '$dockerTag')
            }
        }

        stage('Docker Push') {
            steps {
                dockerECRImagePush('$imageName', '$dockerTag', 'ap-south-1')
            }
        }

        stage('Update Helm Values') {
            steps {
                dir('helm') {
                    sh """
                        sed -i 's|__FRONTEND_IMAGE_REPOSITORY__|${imageName}|g' values.yaml
                        sed -i 's|__FRONTEND_IMAGE_TAG__|${dockerTag}|g' values.yaml
                    """
                }
            }
        }

        stage('Kubernetes Deploy - DEV') {
            when { branch 'dev' }
            steps { kubernetesEKSHelmDeploy('movie-analyzer-frontend', 'dev') }
        }

        stage('Kubernetes Deploy - STAGING') {
            when { branch 'staging' }
            steps { kubernetesEKSHelmDeploy('movie-analyzer-frontend', 'staging') }
        }

        stage('Kubernetes Deploy - PROD (Inactive Slot)') {
            when {
                allOf {
                    branch 'master'
                    expression { return params.DEPLOY_TO_PROD == true }
                }
            }
            steps {
                kubernetesEKSHelmBlueGreenDeploy('movie-analyzer-frontend', "${imageName}", "${dockerTag}", 'prod')
            }
        }
    }
}
