# Helios Deploy Action

Composite Action для деплоя статического сайта на **Helios (ITMO, FreeBSD)** в `~/public_html` по SSH  **с использованием пароля**.

## Возможности
- Копирует локальную папку со статикой на Helios
- Опционально очищает `~/public_html` перед выкладкой
- Не требует rsync/ключей (используется `sshpass`)

## Быстрый старт

Создайте workflow `.github/workflows/deploy.yml` в вашем проекте:

```yaml
name: Deploy to Helios

on:
  workflow_dispatch:
    inputs:
      website_dir:
        description: "Папка со статикой"
        required: true
        default: "site/output"
      clean:
        description: "Очистить ~/public_html"
        required: true
        default: "true"
     push:
       branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Helios
        uses: YOUR_ORG/helios-deploy-action@v1
        with:
          helios_user: ${{ secrets.HELIOS_USER }}
          helios_password: ${{ secrets.HELIOS_PASSWORD }}
          website_dir: ${{ github.event.inputs.website_dir }}
          clean: ${{ github.event.inputs.clean }}
          # опционально:
          # helios_host:
          # helios_port: