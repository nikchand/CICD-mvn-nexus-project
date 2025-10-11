pipeline {
    agent any

    environment {
        PATH = "/usr/bin:/usr/share/maven/bin:${env.PATH}"  
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_CRED_ID = "nexus-creds"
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
                    // Get version from Maven
                    def version = sh(
                        script: "mvn help:evaluate -Dexpression=project.version -q -DforceStdout",
                        returnStdout: true
                    ).trim()
                    echo "Project version: ${version}"

                    // Set environment variables explicitly
                    env.VERSION = version
                    env.WAR_FILE = "target/${env.ARTIFACT_ID}-${env.VERSION}.war"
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
                        nexusUrl: env.NEXUS_URL,
                        repository: env.NEXUS_REPO,
                        groupId: env.GROUP_ID,
                        version: env.VERSION,
                        credentialsId: env.NEXUS_CRED_ID,
                        artifacts: [
                            [
                                artifactId: env.ARTIFACT_ID,
                                classifier: '',
                                file: env.WAR_FILE,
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
