pipeline {
    agent any
    triggers { githubPush() }
    environment {
        IMAGE = "marammohamed1/3mpwqufenecm2q3jbxjohjsw58x_4dmvfptarmkkdgqfusk2k"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { dir('backend') { sh 'mvn clean package -DskipTests' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh 'mvn test' } }
        }
        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE:latest -t $IMAGE:$BUILD_NUMBER .'
                }
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker push $IMAGE:latest'
                    sh 'docker push $IMAGE:$BUILD_NUMBER'
                }
            }
        }
    }
    post {
        always { sh 'docker logout || true' }
    }
}
