# Registro de seguridad · Sistema Alumnos

Estudiante: Benjamín Alejandro Rivera Chamorro   Repositorio: https://github.com/beriverac-dot/proyecto   Fecha: 27/11/2026

Completa este registro a medida que avanzas. Cada fila debe poder seguirse hasta un **build de Jenkins**
y un **commit** (usa el identificador `VULN-xx` en el mensaje del commit).

## 1. Revisiones de seguridad realizadas

| # | Etapa del SDLC | Herramienta / técnica | Build | Resultado (resumen) |
|---|---|---|---|---|
| R1 | Código (SAST) | Bandit en el pipeline | #2 / #3 | Build #2 detectó 4 hallazgos (High/Medium/Low) en `app.py`; Build #3 verificó 0 hallazgos tras mitigación |
| R2 | Dependencias (SCA) | pip-audit en el pipeline | #2 | Detectó vulnerabilidades conocidas en paquetes antiguos (`Flask 2.2.2`, `Werkzeug 2.2.2`, `Jinja2 3.1.2`) |
| R3 | Pruebas dinámicas (DAST) | OWASP ZAP sobre staging | #2 / #3 | Escaneo spider, pasivo y activo ejecutado sobre staging (`http://jenkins:5001`) |
| R4 | Revisión manual | Lectura de `app.py` | — | Se identificaron 5 vulnerabilidades críticas/medias (CWE-798, CWE-89, CWE-79, CWE-328, CWE-489) |
| R5 | Producción | Grafana + Prometheus | — | Monitoreo continuo de métricas `/metrics` y detección de incidentes en tiempo real |

## 2. Vulnerabilidades identificadas y corregidas

| ID | Vulnerabilidad (CWE) | Detectada por | Ubicación | Riesgo | Corrección aplicada | Commit | Build que lo verifica |
|---|---|---|---|---|---|---|---|
| VULN-01 | Secretos y credenciales hardcodeadas (CWE-798) | Bandit / Revisión manual | `app.py:23-25` | Alto | Lectura de `SECRET_KEY`, `ADMIN_USUARIO` y `ADMIN_CLAVE_HASH` desde variables de entorno (`os.environ.get`) | `<hash_vuln01>` | #3 |
| VULN-02 | Inyección SQL / SQLi (CWE-89) | Bandit / Revisión manual | `app.py:167-175` | Crítico | Uso de consulta SQL parametrizada con placeholders `?` en `/alumnos/buscar` y ocultamiento de detalles SQL en errores 500 | `<hash_vuln02>` | #3 |
| VULN-03 | Cross-Site Scripting Reflejado / XSS (CWE-79) | OWASP ZAP / Revisión manual | `app.py:124-129` | Alto | Sanitización del parámetro `name` mediante `markupsafe.escape()` antes de renderizar HTML en `/hello` | `<hash_vuln03>` | #3 |
| VULN-04 | Uso de función hash criptográfica débil MD5 (CWE-328) | Bandit / Revisión manual | `app.py:180-189` | Medio | Reemplazo de `hashlib.md5` por `werkzeug.security.check_password_hash` y comparación en tiempo constante con `hmac.compare_digest` | `<hash_vuln04>` | #3 |
| VULN-05 | Modo Debug activo en producción (CWE-489) | Bandit / Revisión manual | `app.py:201-203` | Alto | Desactivación de `debug=True` por defecto, controlado vía variable de entorno `FLASK_DEBUG` en `false` | `<hash_vuln05>` | #3 |

(Agrega las filas que necesites.)

## 3. Resultados de OWASP ZAP

| Alerta de ZAP | Riesgo | URL de ejemplo | VULN relacionada | Cómo se mitiga | ¿Mitigada? Build |
|---|---|---|---|---|---|
| | | | | | |

## 4. Monitoreo e incidentes

| Hora | Panel / métrica de Grafana | Qué se observó | Entorno | Clasificación | Acción de respuesta | Verificación |
|---|---|---|---|---|---|---|
| | | | | | | |

## 5. Gestión de dependencias

| Paquete | Versión inicial | Vulnerabilidades (IDs) | Versión final | Origen del cambio (PR de Dependabot / manual) | ¿Pruebas, pip-audit y ZAP siguen OK? Build |
|---|---|---|---|---|---|
| Flask | 2.2.2 | | | | |
| Werkzeug | 2.2.2 | | | | |
| Jinja2 | 3.1.2 | | | | |
| gunicorn | 21.2.0 | | | | |
| prometheus-client | 0.17.1 | | | | |

## 6. Trazabilidad

Pega aquí (o adjunta) el `TRAZABILIDAD.md` del último build y completa un recorrido por cada actividad del pipeline:

| Actividad | Hallazgo | Build que lo detectó | Commit / PR que lo resolvió | Build que lo verificó | Versión en producción |
|---|---|---|---|---|---|
| Revisión de seguridad (Bandit) | | #__ | | #__ | |
| Prueba automatizada (OWASP ZAP) | | #__ | | #__ | |
| Gestión de dependencias (Dependabot) | | #__ | PR #__ | #__ | |
