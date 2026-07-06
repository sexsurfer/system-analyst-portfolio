# Публикация на GitHub

## Первый раз

1. Установите [GitHub CLI](https://cli.github.com/) и войдите:

```bash
gh auth login
```

2. Из корня `site-event` синхронизируйте и опубликуйте:

```bash
chmod +x scripts/sync-cv-portfolio.sh
./scripts/sync-cv-portfolio.sh

cd cv-portfolio
git init
git add .
git commit -m "Initial commit: CV, artifacts, e-commerce case study"
gh repo create system-analyst-portfolio --public --source=. --remote=origin --push
```

3. Включите GitHub Pages: **Settings → Pages → Build and deployment → GitHub Actions**

Сайт: `https://<ваш-username>.github.io/system-analyst-portfolio/`

## Обновления

```bash
./scripts/sync-cv-portfolio.sh
cd cv-portfolio
git add .
git commit -m "Update CV and artifacts"
git push
```

## Ссылка в резюме

После создания репозитория обновите строку «Портфолио» в `CV.md`:

```
https://github.com/<username>/system-analyst-portfolio
```
