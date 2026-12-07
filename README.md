# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

CI проверяет код через Pylint и pytest, собирает Docker-образ и проверяет его запуск запросом на `/health`. При push в `main` проверенный образ публикуется в GHCR. Pull Request запускает проверки образа.

- Health endpoint `/health`
- Образ `ghcr.io/ganeuxa/devops-ci-app`
- Workflow `.github/workflows/ci.yml`
