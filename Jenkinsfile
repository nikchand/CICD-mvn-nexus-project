pipeline {
    agent any

    environment {
        PATH = "/usr/bin:/usr/share/maven/bin:${env.PATH}"  
        NEXUS_URL = "34.227.103.6:8081"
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
                    // Try using readMavenPom first
                    def pomVersion = null
                    try {
                        def pom = readMavenPom file: 'pom.xml'
                        pomVersion = pom.version
                    } catch (err) {
                        echo "readMavenPom failed, fallback to grep"
                        pomVersion = sh(
                            script: "grep -m1 '<version>' pom.xml | head -1 | sed 's/.*<version>\\(.*\\)<\\/version>.*/\\1/'",
                            returnStdout: true
                        ).trim()
                    }

                    if (!pomVersion) {
                        error "Could not determine project version!"
                    }

                    env.VERSION = pomVersion
                    env.WAR_FILE = "target/${ARTIFACT_ID}-${env.VERSION}.war"

                    if (!fileExists(env.WAR_FILE)) {
                        error "WAR file does not exist: ${env.WAR_FILE}"
                    }

                    echo "Project version: ${env.VERSION}"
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
