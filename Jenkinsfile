pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Получение исходного кода'

                script {
                    def scmVars = checkout scm
                    env.GIT_BRANCH = scmVars.GIT_BRANCH
                    echo "Текущая ветка: ${env.GIT_BRANCH}"
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Сборка образа backend'

                bat 'docker build -t esports-backend:ci .'

                echo 'Сборка образа frontend'

                bat 'docker build -t esports-frontend:ci ./client'
            }
        }

        stage('Tests') {
            steps {
                echo 'Запуск 24 автотестов в контейнере'

                bat 'docker run --rm esports-backend:ci python manage.py test'
            }
        }
            stage('Push Images') {
            when {
                expression {
                    env.GIT_BRANCH == 'origin/main' ||
                    env.GIT_BRANCH == 'main'
                }
            }

            steps {
                echo 'Публикация образов в Docker Hub'

                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-verified',
                    usernameVariable: 'HUB_USER',
                    passwordVariable: 'HUB_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        python -c "import os, subprocess; subprocess.run(['docker', 'login', '-u', os.environ['HUB_USER'].strip(), '--password-stdin'], input=os.environ['HUB_TOKEN'].strip().encode('utf-8'), check=True)"
                    '''

                    script {
                        try {
                            bat 'docker tag esports-backend:ci orgewap/esports-backend:latest'

                            bat 'docker tag esports-frontend:ci orgewap/esports-frontend:latest'

                            bat 'docker push orgewap/esports-backend:latest'

                            bat 'docker push orgewap/esports-frontend:latest'
                        }
                        finally {
                            bat 'docker logout'
                        }
                    }
                }
            }
        }
        stage('Deploy') {
            when {
                expression {
                    env.GIT_BRANCH == 'origin/main' ||
                    env.GIT_BRANCH == 'main'
                }
            }

            steps {
                echo 'Загрузка образов из Docker Hub'

                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-verified',
                    usernameVariable: 'HUB_USER',
                    passwordVariable: 'HUB_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        python -c "import os, subprocess; subprocess.run(['docker', 'login', '-u', os.environ['HUB_USER'].strip(), '--password-stdin'], input=os.environ['HUB_TOKEN'].strip().encode('utf-8'), check=True)"
                    '''

                    script {
                        try {
                            bat 'docker compose pull --policy always'
                        }
                        finally {
                            bat 'docker logout'
                        }
                    }
                }

                echo 'Обновление контейнеров'

                bat 'docker compose up -d --no-build --pull never --force-recreate'

                echo 'Проверка состояния контейнеров'

                bat 'docker compose ps'

                echo 'Проверка доступности сайта'

                powershell '''
                    for ($i = 0; $i -lt 30; $i++) {
                        try {
                            $frontend = Invoke-WebRequest -Uri 'http://localhost:8082/' -UseBasicParsing -TimeoutSec 3

                            $backend = Invoke-WebRequest -Uri 'http://localhost:8082/admin/login/' -UseBasicParsing -TimeoutSec 3

                            if ($frontend.StatusCode -eq 200 -and $backend.StatusCode -eq 200) {
                                Write-Output 'Application is running'
                                exit 0
                            }
                        }
                        catch {
                            Start-Sleep -Seconds 2
                        }
                    }

                    throw 'Application startup failed'
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline для ${env.GIT_BRANCH} успешно завершен"
        }

        failure {
            echo "Pipeline для ${env.GIT_BRANCH} завершен с ошибкой"
        }
    }
}