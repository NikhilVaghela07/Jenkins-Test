pipeline {
    agent any
    
    parameters {
        gitParameter name: 'BRANCH', 
                     type: 'PT_BRANCH', 
                     defaultValue: 'main', 
                     description: 'Select the branch to build',
                     branchFilter: 'origin/(.*)',
                     useRepository: 'https://github.com/NikhilVaghela07/Jenkins-Test.git' 
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: "${params.BRANCH}",  url: 'https://github.com/NikhilVaghela07/Jenkins-Test.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                echo "${params.BRANCH}"
                sh "docker build -t kena:${params.BRANCH} ."
                echo "Docker Image is Building Done"
            }
        }
        stage('Scaning Docker Image') {
            steps {
                echo "Scanning image kena:${params.BRANCH} with Trivy..."
                sh """
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v /tmp/trivy-cache:/root/.cache/ \
                      aquasec/trivy:latest image \
                      kena:${params.BRANCH}
                """
            }
        }
        stage('Login to Docker Hub') {
            steps {
                echo "Login Start ..."
                withCredentials([usernamePassword(credentialsId: 'Docker', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                sh "echo \$PASS | docker login -u \$USER --password-stdin"
                echo "Login Done ..."
                echo "Pushing image in Docker Hub..."
                sh "docker tag kena:${params.BRANCH} \$USER/kena:${params.BRANCH}""
                sh "docker push \$USER/kena:${params.BRANCH}'
                sh "docker logout"
                }
            }
        }
    }
}