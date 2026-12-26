# kaosu

Project management made easy. Self-hosted канбан, таймлайн занятости,
markdown-документы, файлообмен и чаты.

Спецификация v0.1: [docs/spec.md](docs/spec.md)
План разработки: [docs/roadmap.md](docs/roadmap.md)

## CI/CD

- Код живёт на GitHub, Gitea тянет pull-mirror каждую минуту.
- CI и CD — только в Gitea Actions (`.gitea/workflows/`): `ci.yml` собирает и
  тестирует API и веб, `deploy.yml` деплоит в Coolify.
- Прод: https://kaosu.crssr.ru
