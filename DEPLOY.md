# Despliegue

## Opción 1: Vercel (recomendado, más rápido)

1. Sube el repo a GitHub
2. Ve a [vercel.com](https://vercel.com) → **Add New Project**
3. Importa el repositorio `saleads-qa-skills`
4. Vercel detectará `vercel.json` automáticamente
5. Click en **Deploy** — listo en ~30 segundos

Tu sitio quedará en: `https://saleads-qa-skills.vercel.app` (o tu dominio custom)

---

## Opción 2: GitHub Pages

1. **Sube el repositorio a GitHub**:
   ```bash
   gh auth login
   gh repo create saleads-qa-skills --public --source=. --remote=origin --push
   ```

2. **Activa GitHub Pages**:
   - **Settings** → **Pages**
   - **Source**: Deploy from a branch
   - **Branch**: `main` → carpeta `/docs`

3. Tu sitio estará en: `https://TU_USUARIO.github.io/saleads-qa-skills/`

---

## Estructura

```
docs/
└── index.html    ← Página de documentación
vercel.json       ← Config para Vercel (opcional)
```
