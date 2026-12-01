pipeline {
    agent any
    environment {
        BACK_IMAGE  = 'maramohamed_5sim1_gestionprojets'
        FRONT_IMAGE = 'maramohamed_5sim1_gestionprojetsfront'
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
                    sh 'docker build -t $BACK_IMAGE:$BUILD_NUMBER -t $BACK_IMAGE:latest .'
                }
                dir('frontend') {
                    sh 'docker build -t $FRONT_IMAGE:$BUILD_NUMBER -t $FRONT_IMAGE:latest .'
                }
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        for IMG in $BACK_IMAGE $FRONT_IMAGE; do
                            docker tag $IMG:$BUILD_NUMBER $DH_USER/$IMG:$BUILD_NUMBER
                            docker tag $IMG:latest $DH_USER/$IMG:latest
                            docker push $DH_USER/$IMG:$BUILD_NUMBER
                            docker push $DH_USER/$IMG:latest
                        done
                    '''
                }
            }
        }
    }
    post {
        always { sh 'docker logout || true' }
    }

        stage('Tests') {
            steps { dir('backend') { sh 'mvn test' } }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }
}
