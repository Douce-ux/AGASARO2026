
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                sh '''
                    set -e
                    rm -rf AGASARO2026-main AGASARO2026-main.zip
                    curl -fL --retry 3 \
                      https://codeload.github.com/Douce-ux/AGASARO2026/zip/refs/heads/main \
                      -o AGASARO2026-main.zip
                    unzip -q AGASARO2026-main.zip
                    test -d AGASARO2026-main/Exam
                    echo "Source code downloaded successfully."
                    ls -la AGASARO2026-main/Exam
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('AGASARO2026-main/Exam') {
                    sh 'npm ci'
                }
            }
        }

        stage('Validate Application') {
            steps {
                dir('AGASARO2026-main/Exam') {
                    sh '''
                        set -e
                        node --check server.js
                        npm list --depth=0
                        echo "Application validation successful."
                    '''
                }
            }
        }

        stage('Security Audit') {
            steps {
                dir('AGASARO2026-main/Exam') {
                    sh '''
                        npm audit --json > npm-audit-report.json || true

                        node -e "
                        const fs = require('fs');
                        const report = JSON.parse(fs.readFileSync('npm-audit-report.json'));
                        const counts = report.metadata?.vulnerabilities || {};
                        console.log('Security audit results:');
                        console.log('Critical:', counts.critical || 0);
                        console.log('High:', counts.high || 0);
                        console.log('Moderate:', counts.moderate || 0);
                        console.log('Low:', counts.low || 0);
                        console.log('Full report saved to npm-audit-report.json');
                        "
                    '''
                }
            }
        }

        stage('Application Smoke Test') {
            steps {
                dir('AGASARO2026-main/Exam') {
                    sh '''
                        set -e
                        PORT=3100 node server.js > app.log 2>&1 &
                        APP_PID=$!
                        trap 'kill $APP_PID 2>/dev/null || true' EXIT

                        for i in $(seq 1 15); do
                            if curl -fsS http://127.0.0.1:3100/ -o /dev/null; then
                                echo "BMI Calculator smoke test passed."
                                exit 0
                            fi
                            sleep 1
                        done

                        cat app.log
                        echo "Application smoke test failed."
                        exit 1
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('AGASARO2026-main/Exam') {
                    sh '''
                        set -e
                        docker build -t agasaro2026/bmi-calculator:1.0 .
                        docker image inspect agasaro2026/bmi-calculator:1.0
                        echo "Docker image built successfully."
                    '''
                }
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set -e
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_TOKEN" | docker login \
                          -u "$DOCKERHUB_USER" --password-stdin

                        docker tag agasaro2026/bmi-calculator:1.0 \
                          "$DOCKERHUB_USER/bmi-calculator:1.0"

                        docker push "$DOCKERHUB_USER/bmi-calculator:1.0"

                        echo "Docker Hub push completed successfully."
                    '''
                }
            }
        }

        stage('Docker Run and Verify') {
            steps {
                sh '''
                    set -e

                    docker rm -f agasaro2026-bmi 2>/dev/null || true

                    docker run -d \
                      --restart unless-stopped \
                      --name agasaro2026-bmi \
                      -p 3101:3000 \
                      agasaro2026/bmi-calculator:1.0

                    for i in $(seq 1 20); do
                        if curl -fsS http://127.0.0.1:3101/ -o /dev/null; then
                            echo "BMI Calculator Docker container is responding."
                            docker ps --filter "name=^/agasaro2026-bmi$"
                            exit 0
                        fi
                        sleep 1
                    done

                    docker logs agasaro2026-bmi
                    echo "Docker container verification failed."
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'AGASARO2026-main/Exam/npm-audit-report.json',
                             allowEmptyArchive: true
        }
        success {
            echo 'BMI Calculator CI/CD and Docker deployment completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check the Console Output.'
        }
    }
}
