# Адвент-календарь 2027

Интерактивный календарь-адвент «Адвент для тебя. 2027» (одностраничный сайт).

## Что внутри

- `index.html` — сам календарь (вся верстка, стили и логика в одном файле).

## Как опубликовать на GitHub Pages (самый простой способ)

1. Создайте новый репозиторий на GitHub: https://github.com/new  
   - **Repository name**: например `advent-calendar-2027` (можно любое имя)
   - **Public** (чтобы работал GitHub Pages бесплатно)
   - Галочки «Add a README / .gitignore / license» **не ставьте** (файлы уже подготовлены)
   - Нажмите **Create repository**

2. На странице нового пустого репозитория нажмите **uploading an existing file** (или **Add file → Upload files**).
3. Перетащите в окно загрузки файлы из этой папки:
   - `index.html`
   - `README.md`
   - `.nojekyll`
   - `.gitignore`
4. Нажмите **Commit changes**.

5. Включите GitHub Pages:
   - Откройте **Settings → Pages** (в меню слева)
   - В блоке **Build and deployment**:
     - **Source**: `Deploy from a branch`
     - **Branch**: `main` / `(root)` → **Save**

6. Через 1–2 минуты сайт будет доступен по адресу:  
   `https://<ваш-логин>.github.io/<имя-репозитория>/`

   Точную ссылку GitHub покажет на той же странице **Settings → Pages** после публикации.

## Если хотите залить через Git (опционально)

В папке проекта выполните команды (подставьте свой логин и имя репозитория):

```bash
git init
git add .
git commit -m "Initial commit: advent calendar"
git branch -M main
git remote add origin https://github.com/<ВАШ-ЛОГИН>/<ИМЯ-РЕПОЗИТОРИЯ>.git
git push -u origin main
```

После этого включите Pages как в шаге 5 выше.
