pipeline {
    agent any

    environment {
        NEXUS_URL = "http://54.227.21.154:8081"
        NEXUS_REPO = "maven-releases-nik"
        NEXUS_CRED_ID = "nexus-credentials-id"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/admin/my-devops-project.git'
            }
        }

        stage('Build WAR') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Upload to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${NEXUS_CRED_ID}", passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                    sh '''
                    curl -v -u $USER:$PASS --upload-file target/myapp-1.0-SNAPSHOT.war \
                    ${NEXUS_URL}/repository/${NEXUS_REPO}/myapp/1.0-SNAPSHOT/myapp-1.0-SNAPSHOT.war
                    '''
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

