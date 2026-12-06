pipeline {
  agent any

  environment {
    APP_SERVER = 'grupo5@192.168.56.20'
  }

  stages {
    stage('Build') {
      steps {
        echo "Empaquetando aplicación - Build #${env.BUILD_NUMBER}"
        sh '''
          rm -rf dist
          mkdir -p dist
          cp index.html dist/index.html
          sed -i "s/__BUILD__/${BUILD_NUMBER}/g" dist/index.html
          sed -i "s/__DATE__/$(date '+%Y-%m-%d %H:%M:%S')/g" dist/index.html
        '''
      }
    }

    stage('Test') {
      steps {
        echo 'Ejecutando pruebas automatizadas...'
        sh '''
          test -f dist/index.html
          grep -q "Despliegue CI/CD - Grupo 5" dist/index.html
          echo "Pruebas unitarias y de estructura: OK"
        '''
      }
    }

    stage('Deploy QA') {
      steps {
        echo 'Desplegando en entorno QA (puerto 8081)...'
        sh '''
          cp dist/index.html dist/qa.html
          sed -i "s/__ENV__/QA (Puerto 8081)/g" dist/qa.html
          scp dist/qa.html ${APP_SERVER}:/var/www/qa/index.html
          curl -fsS http://192.168.56.20:8081 | grep -q "Grupo 5"
        '''
      }
    }

    stage('Aprobación Producción') {
      steps {
        input message: '¿Validaste QA y apruebas el despliegue a Producción?',
              ok: 'Aprobar y Desplegar',
              submitter: 'admin,prod_user'
      }
    }

    stage('Deploy Producción') {
      steps {
        echo 'Desplegando en entorno Producción (puerto 8082)...'
        sh '''
          cp dist/index.html dist/prod.html
          sed -i "s/__ENV__/PRODUCCION (Puerto 8082)/g" dist/prod.html
          scp dist/prod.html ${APP_SERVER}:/var/www/prod/index.html
          curl -fsS http://192.168.56.20:8082 | grep -q "Grupo 5"
        '''
      }
    }
  }

  post {
    success {
      echo 'Pipeline CI/CD completado exitosamente en QA y Producción.'
    }
    failure {
      echo 'El pipeline falló. Revisa el Console Output.'
    }
  }
}
