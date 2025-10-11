pipeline {
    agent any
    environment {
        PATH = "/usr/share/maven/bin:${env.PATH}"
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_REPO = "maven-releases-nik"
        NEXUS_CRED_ID = "nexus-credentials-id"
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
                    nexusUrl: '34.227.103.6:8081',
                    repository: 'maven-releases-nik',
                    groupId: 'com.example',
                    version: '1.0',
                    credentialsId: 'nexus-credentials-id',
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
