# Formulaire d'inscription saisonniers

Formulaire Vue 3 + Vite + Tailwind CSS pour l'inscription de saisonniers.

## Lancer en local

```bash
npm install
npm run dev
```

Ouvrez http://localhost:5173

## Configuration de l'envoi d'email (Formspree)

1. Créez un compte sur https://formspree.io
2. Créez un nouveau formulaire lié à **oa.for.dev@gmail.com**
3. Copiez votre identifiant de formulaire (ex: `xabcdefg`)
4. Remplacez `xpwpygod` dans `src/components/InscriptionForm.vue` par votre identifiant

## Build pour la production

```bash
npm run build
```

Les fichiers générés se trouvent dans le dossier `dist/`.
