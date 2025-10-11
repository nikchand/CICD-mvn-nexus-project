pipeline {
    agent any

    environment {
        PATH = "/usr/bin:/usr/share/maven/bin:${env.PATH}"  // Ensure Maven is in PATH
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_REPO = "maven-releases-nik"
        NEXUS_CRED_ID = "nexus-creds"   // Updated to match your Jenkins credential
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
                // Use full Maven path and build the project
                sh '/usr/bin/mvn clean package'
            }
        }

        stage('Upload to Nexus') {
            steps {
                // Upload the WAR file that Maven actually created
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: '34.227.103.6:8081',
                    repository: 'maven-releases-nik',
                    groupId: 'com.example',
                    version: '1.0-SNAPSHOT',   // Matches the generated WAR
                    credentialsId: 'nexus-creds',
                    artifacts: [
                        [
                            artifactId: 'myapp',
                            classifier: '',
                            file: 'target/myapp-1.0-SNAPSHOT.war',  // Correct WAR file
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
