pipeline {
    agent any

    environment {
        PATH = "/usr/bin:/usr/share/maven/bin:${env.PATH}"  
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_CRED_ID = "nexus-creds"
        WAR_FILE = "" // will set dynamically
        NEXUS_REPO = "maven-releases-nik"
        GROUP_ID = "com.example"
        ARTIFACT_ID = "myapp"
        VERSION = "" // will set dynamically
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

        stage('Set WAR Path and Version') {
            steps {
                script {
                    // Extract version from pom.xml using grep/sed
                    env.VERSION = sh(
                        script: "grep -m1 '<version>' pom.xml | head -1 | sed 's/.*<version>\\(.*\\)<\\/version>.*/\\1/'",
                        returnStdout: true
                    ).trim()

                    env.WAR_FILE = "target/${ARTIFACT_ID}-${env.VERSION}.war"
                    echo "WAR file path: ${env.WAR_FILE}"
                }
            }
        }

        stage('Upload to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: "${NEXUS_URL}",
                    repository: "${NEXUS_REPO}",
                    groupId: "${GROUP_ID}",
                    version: "${VERSION}",
                    credentialsId: "${NEXUS_CRED_ID}",
                    artifacts: [
                        [
                            artifactId: "${ARTIFACT_ID}",
                            classifier: '',
                            file: "${WAR_FILE}",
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
