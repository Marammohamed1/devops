pipeline {
    agent any
    environment {
        IMAGE = "<ton-user-dockerhub>/<nomprenom>_<classe>_gestionprojets"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Start MySQL (tests)') {
            steps { sh 'docker compose -p devops up -d mysql' }
        }
        stage('Maven Build') {
            steps { dir('backend') { sh 'mvn clean package -DskipTests' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh 'mvn test' } }
        }
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh '''mvn sonar:sonar \
                              -Dsonar.projectKey=devops-gestion-projets \
                              -Dsonar.host.url=http://localhost:9000 \
                              -Dsonar.token=$SONAR_TOKEN'''
                    }
                }
            }
        }
        stage('Docker Build') {
            steps { dir('backend') { sh 'docker build -t $IMAGE:latest .' } }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker push $IMAGE:latest'
                }
            }
        }
        stage('Deploy') {
            steps { sh 'docker compose -p devops up -d' }
        }
    }
}
