pipeline {
    agent any
    tools {
        jdk 'jdk17'
        nodejs 'node16'
    }
    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }
    stages {
        stage('clean workspace') {
            steps { cleanWs() }
        }
        stage('Checkout from Git') {
            steps {git branch: 'main', url: 'https://github.com/Utkarshchauhan01/netflix-devsecops.git' }
        }
        stage('Sonarqube Analysis') {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh '$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Netflix -Dsonar.projectKey=Netflix'
                }
            }
        }
        stage('quality gate') {
            steps {
                script { waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token' }
            }
        }
        stage('Install Dependencies') {
            steps { sh 'npm install' }
        }
        stage('OWASP FS SCAN') {
            steps {
                dependencyCheck(odcInstallation: 'DP-Check', nvdCredentialsId: 'nvd-api-key', additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit --disableOssIndex')
                dependencyCheckPublisher(pattern: '**/dependency-check-report.xml')
            }
        }
        stage('TRIVY FS SCAN') {
            steps { sh 'trivy fs . > trivyfs.txt' }
        }
        stage('Docker Build & Push') {
            steps {
                script {
                    withCredentials([string(credentialsId: 'tmdb-api-key', variable: 'TMDB_KEY')]) {
                        withDockerRegistry(credentialsId: 'docker') {
                            sh 'docker build --build-arg TMDB_V3_API_KEY=$TMDB_KEY -t netflix .'
                            sh 'docker tag netflix zonicxd/netflix:latest'
                            sh 'docker push zonicxd/netflix:latest'
                        }
                    }
                }
            }
        }
        stage('TRIVY') {
            steps { sh 'trivy image zonicxd/netflix:latest > trivyimage.txt' }
        }
        stage('Deploy to container') {
            steps {
                sh 'docker rm -f netflix || true'
                sh 'docker ps -aq --filter publish=8081 | xargs -r docker rm -f'
                sh 'docker run -d --name netflix -p 8081:80 zonicxd/netflix:latest'
            }
        }
    }
}
