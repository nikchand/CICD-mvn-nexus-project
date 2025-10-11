pipeline {
    agent {
        docker {
            image 'maven:3.9.5-openjdk-11'   // Maven pre-installed image
            args '-v $HOME/.m2:/root/.m2'    // Optional: cache Maven dependencies
        }
    }

    environment {
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_REPO = "maven-releases-nik"
        NEXUS_CRED_ID = "nexus-credentials-id"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'jenkins-ssh-key',   // GitHub SSH key
                    url: 'git@github.com:nikchand/CICD-mvn-nexus-project.git'
            }
        }

        stage('Build WAR') {
            steps {
                sh 'mvn clean package'   // Build the release WAR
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
                    version: '1.0',                       // Release version
                    credentialsId: "${NEXUS_CRED_ID}",
                    artifacts: [
                        [
                            artifactId: 'myapp',
                            classifier: '',
                            file: 'target/myapp-1.0.war',  // Release WAR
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
