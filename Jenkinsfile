pipeline {
    agent any

    environment {
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_REPO = "maven-releases-nik"
        NEXUS_CRED_ID = "nexus-credentials-id"
        PATH = "/usr/bin:$PATH"   // Ensure Jenkins sees mvn
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'jenkins-ssh-key',
                    url: 'git@github.com:nikchand/CICD-mvn-nexus-project.git'
            }
        }

        stage('Build WAR') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Upload to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: "${NEXUS_URL}",
                    repository: "${NEXUS_REPO}",
                    groupId: 'com.example',
                    version: '1.0',
                    credentialsId: "${NEXUS_CRED_ID}",
                    artifacts: [
                        [
                            artifactId: 'myapp',
                            classifier: '',
                            file: 'target/myapp-1.0.war',
                            type: 'war'
                        ]
                    ]
                )
            }
        }

        stage('Deploy via Ansible') {
            steps {
                sh 'ansible-playbook -i ansible/inventory ansible/deploy.yml'
            }
        }
    }
}
