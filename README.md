# Médiathèque Chalucet — Toulon

Page de présentation de la médiathèque Chalucet (Toulon) : un lieu culturel installé dans l'ancien hôpital Chalucet, entre patrimoine hospitalier et architecture contemporaine.

## Contenu

- `index.html` — page unique, autonome (HTML + CSS + JS, aucune dépendance hors Google Fonts)
- `img/` — photographies optimisées
- `dev-environment-guide.md` — guide de mise en place de l'environnement de développement

## Langues

La page existe en **français** (par défaut), **anglais**, **russe** et **chinois**. Le sélecteur FR / EN / RU / 中文 se trouve dans la barre de navigation.

- Choix mémorisé dans `localStorage` (`chalucet-lang`) ;
- langue forçable par l'URL : `?lang=en`, `?lang=ru`, `?lang=zh` ;
- balises `hreflang` déclarées dans l'en-tête.

Les traductions vivent dans l'objet `I18N` du script en bas de `index.html` : chaque texte du HTML porte un attribut `data-i18n="clé"` (ou `data-i18n-aria` pour les libellés d'accessibilité). Pour ajouter une langue, ajouter une entrée dans `I18N`, dans `META` et dans `LOCALES`, puis un bouton dans le sélecteur.

## Voir la page

Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
python3 -m http.server 8000
```

Puis http://localhost:8000

## Crédits

Design & direction artistique : **Laurent Pinson**.
Photographies : © Lisa Ricciotti, © D. Huguenin / Vezzoni & Associés, Enssib, Infociments.
Page de présentation non officielle, réalisée à partir d'informations publiques.
