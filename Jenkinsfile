// Jenkinsfile - Pipeline de "Sistema Alumnos" (SecureDev · Evaluación Parcial 3 · OCY1102)
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 40, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    // Revisa GitHub cada ~3 minutos: cada push (tuyo o un PR de Dependabot fusionado) dispara un build.
    triggers {
        pollSCM('H/3 * * * *')
    }

    environment {
        PIP_DISABLE_PIP_VERSION_CHECK = '1'
        BANDIT_STATUS = '0'
        PIPAUDIT_STATUS = '0'
        ZAP_STATUS = '0'
    }

    stages {
        stage('Build') {
            steps {
                script {
                    def sha = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
                    env.APP_VERSION = "1.0.${env.BUILD_NUMBER}+${sha}"
                }
                echo "Versión de este build: ${env.APP_VERSION}"
                sh 'git log -1 --format="Commit %h de %an: %s"'
                sh 'rm -rf .venv reports && mkdir -p reports'
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install --quiet -r requirements.txt -r requirements-dev.txt'
                sh '.venv/bin/python -m compileall -q app.py'
            }
        }

        stage('Test') {
            steps {
                sh '.venv/bin/python -m pytest --junitxml=reports/junit.xml'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'reports/junit.xml'
                }
            }
        }

        // >>> [SEGURIDAD]: SAST con Bandit y SCA con pip-audit
        stage('Security Review (SAST)') {
            steps {
                script {
                    env.BANDIT_STATUS = sh(
                        returnStatus: true,
                        script: '/opt/herramientas/bin/bandit -r app.py -f json -o reports/bandit.json && /opt/herramientas/bin/bandit -r app.py'
                    ).toString()
                }
                echo "Estado Bandit: ${env.BANDIT_STATUS}"
            }
        }

        stage('Dependency Management') {
            steps {
                script {
                    env.PIPAUDIT_STATUS = sh(
                        returnStatus: true,
                        script: '/opt/herramientas/bin/pip-audit -r requirements.txt -f json -o reports/pip-audit.json && /opt/herramientas/bin/pip-audit -r requirements.txt'
                    ).toString()
                }
                echo "Estado pip-audit: ${env.PIPAUDIT_STATUS}"
            }
        }

        // >>> [ZAP]: Despliegue en Staging (5001) y DAST con OWASP ZAP
        stage('Deploy Staging') {
            steps {
                sh 'bash scripts/deploy.sh staging 5001'
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                script {
                    env.ZAP_STATUS = sh(
                        returnStatus: true,
                        script: 'python3 scripts/zap_scan.py'
                    ).toString()
                }
                echo "Estado OWASP ZAP: ${env.ZAP_STATUS}"
            }
        }

        // >>> [GATE]: Solo despliega a Producción si SAST y DAST pasaron limpios (código 0)
        stage('Deploy Producción') {
            when {
                expression {
                    return env.BANDIT_STATUS == '0' && env.ZAP_STATUS == '0'
                }
            }
            steps {
                sh 'bash scripts/deploy.sh produccion 5000'
                script { env.PRODUCCION = env.APP_VERSION }
            }
        }
    }

    post {
        always {
            withEnv(["RESULTADO=${currentBuild.currentResult}"]) {
                sh 'python3 scripts/trazabilidad.py'
            }
            archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true
        }
    }
}