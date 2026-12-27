pipeline {
    agent any

    triggers {
        // mira el repo cada minuto, si hay un commit nuevo se lanza solo
        pollSCM('* * * * *')
    }

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Commit descargado') {
            steps {
                sh 'git log -1 --oneline'
            }
        }
        stage('Construir imagen') {
            steps {
                sh 'docker compose build'
            }
        }
        stage('Parar lo anterior') {
            steps {
                sh 'docker compose down'
            }
        }
        stage('Levantar con Docker') {
            steps {
                sh 'docker compose up -d'
                sh 'curl -fsSL --retry 15 --retry-delay 2 --retry-all-errors -o /dev/null http://localhost:8272'
            }
        }
        stage('Desplegar en Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/'
                sh 'kubectl rollout restart deployment/vtt'
                sh 'kubectl rollout status deployment/vtt --timeout=180s'
                sh 'curl -fsSL --retry 15 --retry-delay 2 --retry-all-errors -o /dev/null http://localhost:30080'
                sh 'kubectl get pods -o wide'
            }
        }
        stage('Resumen') {
            steps {
                echo 'Esta etapa la he añadido cambiando solo el Jenkinsfile en GitHub'
                sh 'kubectl get deployment vtt'
            }
        }
    }

    post {
        success { echo 'Todo OK: Docker en el 8272 y Kubernetes en el 30080' }
        failure { echo 'Algo ha fallado, mirar el log' }
        always  { sh 'docker image prune -f' }
    }
}
