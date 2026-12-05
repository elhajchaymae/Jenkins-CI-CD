
pipeline {
    agent any

    environment {
        GITHUB_REPO = 'https://github.com/elhajchaymae/Jenkins-CI-CD.git'
    }

    stages {

        // ETAPE 1 : CHECKOUT
        stage('1. Checkout') {
            steps {
                deleteDir()

                withCredentials([string(
                    credentialsId: 'github-token',
                    variable: 'GITHUB_TOKEN'
                )]) {
                    sh '''
                        set +x

                        ASKPASS=$(mktemp)
                        trap 'rm -f "$ASKPASS"' EXIT

                        cat > "$ASKPASS" <<'EOF'
#!/bin/sh
case "$1" in
    *Username*) echo "x-access-token" ;;
    *Password*) echo "$GITHUB_TOKEN" ;;
esac
EOF

                        chmod +x "$ASKPASS"

                        export GIT_ASKPASS="$ASKPASS"
                        export GIT_TERMINAL_PROMPT=0

                        git clone --branch main \
                            --single-branch "$GITHUB_REPO" .
                    '''
                }
            }
        }

        // ETAPE 2 : SETUP VIRTUAL ENVIRONMENT
        stage('2. Setup Virtual Environment') {
            steps {
                sh '''
                    echo "Python version:"
                    python3 --version

                    echo "Creating virtual environment..."
                    rm -rf .venv
                    python3 -m venv --without-pip .venv
                    echo "Installing pip manually..."
                    .venv/bin/python -m zipfile -e /usr/share/python-wheels/pip-25.1.1-py3-none-any.whl .venv/lib/python3.13/site-packages
                    echo "Installing dependencies..."
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/python -m pip install -r requirements.txt
                    .venv/bin/python -m pip install pytest pytest-cov
                '''
            }
        }

        // ETAPE 3 : RUN TESTS
        stage('3. Run Tests') {
            steps {
                sh '''
                    mkdir -p reports

                    echo "Executing tests..."
                    .venv/bin/python -m pytest -v test_app.py \
                        --junitxml=reports/pytest-results.xml \
                        --cov=app \
                        --cov-report=term-missing \
                        --cov-report=html:reports/coverage
                '''
            }

            post {
                always {
                    junit testResults: 'reports/pytest-results.xml',
                        allowEmptyResults: true

                    archiveArtifacts artifacts: 'reports/coverage/**',
                                    allowEmptyArchive: true
                }
            }
        }
        // ETAPE 4 : DEPLOY
        stage('4. Deploy') {
            steps {
                sh '''
                    echo "Starting Flask application with Gunicorn..."

                    export HOST=0.0.0.0
                    export PORT=5000
                    export APP_MODULE=app:app

                    nohup .venv/bin/gunicorn \
                        --bind ${HOST}:${PORT} \
                        ${APP_MODULE} \
                        > gunicorn.log 2>&1 &

                    sleep 3

                    if curl -s http://localhost:${PORT}/ > /dev/null; then
                        echo "Application deployed successfully!"
                    else
                        echo "Deployment failed. Check gunicorn.log"
                        cat gunicorn.log
                        exit 1
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
