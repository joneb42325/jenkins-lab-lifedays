pipeline {
  agent { label 'jenkins-agent' }
  environment {
    DEPLOY_HOST = '192.168.1.135'
    DEPLOY_DIR  = '/opt/app'
  }
  stages {
    stage('Test') {
      steps {
        sh '''
          python3 -m venv .venv
          .venv/bin/pip install -r requirements-dev.txt
          .venv/bin/python -m pytest -q
        '''
      }
    }
    stage('Package') {
      steps {
        sh '''
          rm -f "../${BUILD_NUMBER}.tar.gz"
          tar -czf "../${BUILD_NUMBER}.tar.gz" \
            --exclude='.git' \
            --exclude='.venv' \
            --exclude='.pytest_cache' \
            --exclude='__pycache__' \
            .
        '''
      }
    }
    stage('Deploy') {
      steps {
        withCredentials([sshUserPrivateKey(
          credentialsId: 'ssh-vladyslav-agent',
          keyFileVariable: 'SSH_KEY',
          usernameVariable: 'SSH_USER'
        )]) {
          sh '''
            ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no "${SSH_USER}@${DEPLOY_HOST}" "mkdir -p ${DEPLOY_DIR}/incoming"
            scp -i "$SSH_KEY" -o StrictHostKeyChecking=no "../${BUILD_NUMBER}.tar.gz" "${SSH_USER}@${DEPLOY_HOST}:${DEPLOY_DIR}/incoming/${BUILD_NUMBER}.tar.gz"
            scp -i "$SSH_KEY" -o StrictHostKeyChecking=no scripts/deploy.sh "${SSH_USER}@${DEPLOY_HOST}:${DEPLOY_DIR}/deploy.sh"
            ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no "${SSH_USER}@${DEPLOY_HOST}" "chmod +x ${DEPLOY_DIR}/deploy.sh && ${DEPLOY_DIR}/deploy.sh ${BUILD_NUMBER}"
          '''
        }
      }
    }
  }
  post {
    always {
      sh 'rm -f "../${BUILD_NUMBER}.tar.gz"'
    }
  }
}
