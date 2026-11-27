pipeline {
  agent any

  environment {
    DOCKERHUB_IMAGE = 'ibrahim790/shooping-cart'
    SONAR_PROJECT_KEY = 'shooping-cart'
  }

  stages {
    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonarqube') {
          script {
            def scannerHome = tool 'sonar-scanner'
            sh """
              ${scannerHome}/bin/sonar-scanner \
                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                -Dsonar.sources=.
            """
          }
        }
      }
    }

    stage('Build and Push Docker Image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'docker-hub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker build -t ${DOCKERHUB_IMAGE}:${BUILD_NUMBER} -t ${DOCKERHUB_IMAGE}:latest .
            docker push ${DOCKERHUB_IMAGE}:${BUILD_NUMBER}
            docker push ${DOCKERHUB_IMAGE}:latest
          '''
        }
      }
    }

    stage('Deploy Container') {
      steps {
        sh '''
          docker rm -f shooping-cart || true
          docker run -d --name shooping-cart -p 8070:80 ${DOCKERHUB_IMAGE}:latest
        '''
      }
    }
  }
}
