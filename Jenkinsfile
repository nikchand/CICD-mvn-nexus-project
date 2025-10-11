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
                    // Get project version from Maven
                    def version = sh(
                        script: "mvn help:evaluate -Dexpression=project.version -q -DforceStdout",
                        returnStdout: true
                    ).trim()
                    env.VERSION = version
                    echo "Project version: ${env.VERSION}"

                    // Dynamically find the WAR file in target/
                    def warFiles = sh(
                        script: "ls target/*.war",
                        returnStdout: true
                    ).trim().split("\n")
                    
                    if (warFiles.length == 0) {
                        error "No WAR file found in target/"
                    }

                    env.WAR_FILE = warFiles[0]
                    echo "WAR file path: ${env.WAR_FILE}"
                }
            }
        }

        stage('Upload to Nexus') {
            steps {
                script {
                    if (!fileExists(env.WAR_FILE)) {
                        error "WAR file does not exist: ${env.WAR_FILE}"
                    }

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
        }

        stage('Deploy via Ansible') {
            steps {
                sh 'ansible-playbook -i ansible/inventory ansible/deploy.yml'
            }
        }
    }
}
