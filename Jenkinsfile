pipeline {
    agent any

    environment {
        PATH = "/usr/bin:/usr/share/maven/bin:${env.PATH}"  // Add Maven binary path
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_REPO = "maven-releases-nik"
        NEXUS_CRED_ID = "nexus-creds"
        MAVEN_CMD = "/usr/bin/mvn"  // full path to Maven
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
                // Build with Maven and set release version to 1.0
                sh "${env.MAVEN_CMD} clean package -Drevision=1.0"
            }
        }

        stage('Upload to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: "${env.NEXUS_URL}",
                    repository: "${env.NEXUS_REPO}",
                    groupId: 'com.example',
                    version: '1.0',
                    credentialsId: "${env.NEXUS_CRED_ID}",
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
