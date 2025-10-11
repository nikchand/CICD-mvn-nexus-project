pipeline {
    agent any

    environment {
        PATH = "/usr/bin:/usr/share/maven/bin:${env.PATH}"  // Ensure Maven is in PATH
        NEXUS_URL = "http://34.227.103.6:8081"
        NEXUS_CRED_ID = "nexus-creds"  // Your Jenkins credentials ID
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
                sh '/usr/bin/mvn clean package'
            }
        }

        stage('Upload to Nexus') {
            steps {
                script {
                    // Determine if this is a snapshot or release
                    def pom = readMavenPom file: 'pom.xml'
                    def version = pom.version
                    def artifactFile = "target/myapp-${version}.war"
                    def repo = version.endsWith('-SNAPSHOT') ? 'maven-snapshots-nik' : 'maven-releases-nik'

                    echo "Uploading ${artifactFile} to repository ${repo}"

                    nexusArtifactUploader(
                        nexusVersion: 'nexus3',
                        protocol: 'http',
                        nexusUrl: '34.227.103.6:8081',
                        repository: repo,
                        groupId: pom.groupId,
                        version: version,
                        credentialsId: "${NEXUS_CRED_ID}",
                        artifacts: [
                            [
                                artifactId: pom.artifactId,
                                classifier: '',
                                file: artifactFile,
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
