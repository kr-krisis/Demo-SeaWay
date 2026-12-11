<p align="center"><img src="logo.svg" alt="SeaWay" height="56"></p>

# SeaWay — інтерактивне демо

Справжній інтерфейс SeaWay, який працює просто в браузері без сервера. Його можна відкрити на телефоні за QR-кодом із презентації.
Основний проєкт (бекенд FastAPI, PostgreSQL/PostGIS, модель LightGBM, Docker) лежить у репозиторії [seaway](https://github.com/kr-krisis/seaway).

* `index.html` — застосунок: вступний екран, тур «Де мій вантаж» із 7 кроків із підказками, вільний перегляд карти й суден, вкладка «Точність прогнозу».
* `data/` — знімок демо-даних: 11 суден, що йдуть Шанхай ⇄ Гданськ, з треками, подіями та прогнозами. Час у знімку автоматично зсувається до поточного моменту.
* `assets/` — зібраний React-застосунок (Vite).
* QR-код генерується на сторінці сам із її адреси. На десктопі він показаний поруч із вступом, там же є кнопка «Завантажити QR» для презентації.

Статичний сайт без збірки, публікується через **GitHub Pages**: Settings → Pages → Deploy from a branch → `main` / `(root)`.
Адреса: https://kr-krisis.github.io/Demo-SeaWay/ (одразу тур: `…/Demo-SeaWay/#tour`).
Можна розгорнути й на Vercel: Framework Preset — **Other**, Build Command і Output Directory лишаються порожніми.

### Як оновити

У репозиторії `seaway`:

```bash
cd backend && python -m scripts.export_demo ../frontend/public/data   # знімок даних
cd ../frontend && npm run build:demo                                   # збірка в frontend/dist-demo
```

Після цього скопіюйте вміст `frontend/dist-demo` сюди.
