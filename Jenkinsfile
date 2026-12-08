pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = "bytenews_ci_${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo '1. Descargando codigo fuente desde GitHub...'
                checkout scm
                script {
                    env.GIT_SHORT_COMMIT = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                }
            }
        }

        stage('Build') {
            steps {
                echo "2. Construyendo y etiquetando imagenes Docker (Build #${env.BUILD_NUMBER} - Commit ${env.GIT_SHORT_COMMIT})..."
                sh '''
                    cp .env.example .env
                    docker compose build
                    docker tag ${COMPOSE_PROJECT_NAME}-web:latest byte-news-web:build-${BUILD_NUMBER}-${GIT_SHORT_COMMIT}
                    docker tag ${COMPOSE_PROJECT_NAME}-api:latest byte-news-api:build-${BUILD_NUMBER}-${GIT_SHORT_COMMIT}
                    docker images | grep byte-news
                '''
            }
        }

        stage('Test') {
            steps {
                echo '3. Levantando servicios y verificando comunicacion interna entre web y api...'
                sh '''
                    docker compose up -d
                    sleep 5
                    echo "Verificando servidor Web (Nginx)..."
                    docker compose exec -T web wget -qO- http://127.0.0.1:80 > /dev/null
                    echo "Verificando comunicacion Web -> API (/api/noticias)..."
                    RESPUESTA=$(docker compose exec -T web wget -qO- http://127.0.0.1:80/api/noticias)
                    echo "Respuesta de la API recibida a traves de Nginx: $RESPUESTA"
                    echo "$RESPUESTA" | grep -q "\\[" || (echo "ERROR: Fallo la comunicacion entre contenedores" && exit 1)
                '''
            }
        }
    }

    post {
        always {
            echo 'Limpiando contenedores temporales de prueba...'
            sh 'docker compose down -v || true'
        }
        success {
            echo "RESULTADO: Pipeline exitoso. Imagenes generadas con etiqueta build-${env.BUILD_NUMBER}-${env.GIT_SHORT_COMMIT}."
        }
        failure {
            echo 'RESULTADO: El pipeline fallo. Revisa los logs.'
        }
    }
}