# Resume — Noé Viricel

CV en Markdown, publié sur [resume.wazo-lab.io](https://resume.wazo-lab.io).

## Éditer

Le contenu est dans [`index.md`](./index.md), le style dans [`index.css`](./index.css).

## Générer le PDF

Le PDF est généré depuis le site live via `wkhtmltopdf`. Prérequis : avoir le binaire `wkhtmltopdf` installé sur le système (disponible sur [wkhtmltopdf.org](https://wkhtmltopdf.org/downloads.html) ou via AUR : `yay -S wkhtmltopdf-static`).

```bash
npm install
npm run generate
```

Le fichier `resume.pdf` est mis à jour à la racine du repo.
