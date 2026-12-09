pipeline {
    agent any
    stages {
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'
                    withSonarQubeEnv('sonarqube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
        stage('Deploy to Docker Server') {
            steps {
                sshPublisher(publishers: [sshPublisherDesc(
                    configName: 'docker-server',
                    transfers: [sshTransfer(
                        sourceFiles: '**/*',
                        execCommand: '''
                            docker rm -f my-app || true
                            docker build -t my-app /home/ubuntu
                            docker run -d --name my-app -p 80:80 my-app
                        '''
                    )]
                )])
            }
        }
    }
}
