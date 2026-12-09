# Historial de Cambios (CHANGELOG) - Byte News 8b

Todos los cambios notables de este proyecto se documentan siguiendo el estándar de **Versionado Semántico (SemVer)**.

## [v3.0.0] - 2026-12-08 (Entrega Final - Escenario 7)
### Agregado
- Integración continua en la nube mediante **GitHub Actions** (`.github/workflows/ci-github-actions.yml`) ejecutándose en cada `push` y `pull_request`.
- Segundo flujo de CI/CD en **CircleCI** (`.circleci/config.yml`) con pruebas automatizadas y publicación de imágenes etiquetadas en **Docker Hub** (`byte-news-web` y `byte-news-api`).
- Etiquetado automático de imágenes Docker por número de build y hash corto de commit en Jenkins (`Jenkinsfile`).
- Archivo `CHANGELOG.md` y etiquetas semánticas oficiales en el repositorio.

## [v2.0.0] - 2026-11-24 (Entrega 2 - Escenario 5)
### Agregado
- Implementación de servidor **Jenkins** en contenedor Docker (`jenkins_ci`) con persistencia en volumen `jenkins_home`.
- Pipeline como código mediante `Jenkinsfile` con etapas `Checkout`, `Build`, `Test` y bloque `post`.
- Automatización mediante `Poll SCM` y credenciales seguras (`github-token-marlon`).
### Corregido
- Eliminación de `container_name` estático en `docker-compose.yml` para evitar conflictos de nombres en ejecuciones concurrentes.
- Uso de IPv4 explícita (`127.0.0.1`) en pruebas internas dentro de Alpine.

## [v1.0.0] - 2026-11-08 (Entrega 1 - Escenario 3)
### Agregado
- Arquitectura inicial de microservicios con Docker y Docker Compose (`web` con Nginx 1.27 Alpine y `api` con Node.js 20.18 Alpine).
- Comunicación interna entre contenedores y persistencia de datos en volumen `byte_news_data`.