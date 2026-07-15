# Jorge Meza — Link tree

Página estática tipo Linktree para el bio de TikTok. Lista las apps y proyectos que vas publicando.

## Abrir en local

Necesita un servidor (ES modules):

```bash
npx --yes serve .
```

Abre la URL que imprime (suele ser `http://localhost:3000`).

## Agregar una app nueva

Edita solo [`links.js`](links.js): agrega un objeto `{ title, description, href }` al array `links` y vuelve a desplegar.
## Deploy en Vercel

1. Sube este repo a GitHub (`jorgemezapaz/link-tree`).
2. En [vercel.com](https://vercel.com): **Add New Project** → importa el repo.
3. Framework: **Other** / estático. Sin build command. Output: raíz.
4. Deploy → copia la URL (ej. `https://link-tree.vercel.app`) al bio de TikTok.

## Links actuales

| App | URL |
|-----|-----|
| Mesa de Dados | https://roll-dice-page.vercel.app |
| Matchup OP TCG | https://app-matchup-tcg.vercel.app |
| Torneos 1v1 / 2v2 | https://tgc-tournament-manager.vercel.app |
